# Research: sources/linux/drivers/clk/qcom/clk-smd-rpm.c

## Purpose
This file implements the Qualcomm clock controller for RPM-over-SMD transports used by many pre-RPMh SoCs. It exposes RPM-managed clocks, branch gates, XO buffers, and selected interconnect bootstrap clocks while handling the special sequencing needed to enable RPM clock scaling and keep early fabric clocks alive.

## Important APIs/data structures
- `struct clk_smd_rpm`: per-clock state with RPM resource type, key, resource ID, active-only flag, branch flag, peer pointer, enabled state, and cached rate.
- `struct rpm_smd_clk_desc`: SoC descriptor containing the exported clock table plus `icc_clks`, count, and `scaling_before_handover` policy.
- `clk_smd_rpm_prepare()`, `clk_smd_rpm_unprepare()`, `clk_smd_rpm_set_rate()`: common clock framework callbacks for normal and branch clocks.
- `clk_smd_rpm_handoff()`: initializes RPM active and sleep votes before Linux registers the clock.
- `clk_smd_rpm_enable_scaling()`: sends the special `QCOM_RPM_SCALING_ENABLE_ID` request required to enable RPM clock scaling.
- `qcom_rpm_smd_write()`: low-level SMD transport used for all active/sleep vote programming.
- Large macro families such as `DEFINE_CLK_SMD_RPM`, `DEFINE_CLK_SMD_RPM_BRANCH`, and `DEFINE_CLK_SMD_RPM_XO_BUFFER_PINCTRL`: static clock instantiation mechanism.

## Control flow
- The file declares a very large library of reusable clock objects, then assembles SoC-specific pointer tables and optional interconnect bootstrap lists.
- Probe starts in `rpm_smd_clk_probe()`, retrieves the parent `qcom_smd_rpm` handle, looks up the matching `rpm_smd_clk_desc`, and chooses the required initialization order.
- Some platforms set `scaling_before_handover`, so probe enables RPM scaling before handoff; other platforms hand off first and enable scaling later.
- Probe handoffs every exported clock and every listed `icc_clks` entry so interconnect-related RPM votes are present before the ICC driver appears.
- After handoff and scaling, probe registers all clock hardware, adds the OF provider, and tries to instantiate a sibling `"icc_smd_rpm"` platform device so the interconnect stack can take over the bootstrap votes.
- Runtime `prepare`/`unprepare` paths mirror the older RPM implementation: compute active and sleep votes from the local clock plus its peer, use max aggregation, convert branch votes to boolean when needed, write active/sleep states, and keep the cached `enabled` bit in sync.
- `set_rate` only pushes updates when the clock is already prepared; otherwise it relies on the next prepare call.

## Dependencies
- Linux common clock framework and platform-device infrastructure.
- Qualcomm SMD RPM transport from `linux/soc/qcom/smd-rpm.h`.
- Clock ID bindings from `dt-bindings/clock/qcom,rpmcc.h`.
- Interconnect bootstrap integration through a dynamically created `"icc_smd_rpm"` platform device.
- Standard kernel locking and endian helpers for RPM message formatting.

## Integration points
- Device tree compatible strings map to different `rpm_smd_clk_desc` tables, each exposing a different subset of the static clock inventory.
- Consumers obtain clocks through the OF provider registered by `devm_of_clk_add_hw_provider()`.
- The file explicitly bridges into the interconnect framework by handing off `icc_clks` and spawning the `icc_smd_rpm` child device.
- Parent clock naming is fixed around `xo` / `xo_board`, so board clock registration elsewhere in the QCOM clock stack must provide those roots.

## Risks
- Initialization order is platform-sensitive because some RPM firmware requires scaling before handoff while others expect the reverse.
- `icc_clks` are only a bootstrap measure; if that handoff set is incomplete, early interconnect clocks may gate before ICC ownership begins.
- Like the RPM variant, Linux assumes firmware rate rounding and only caches requested rates, not the exact delivered hardware rate.
- The file contains many SoC tables and shared static clock objects, which raises the chance of index mismatches or accidental reuse errors when adding platforms.
- Failure to register the `icc_smd_rpm` helper device does not unwind clock registration, so interconnect integration can degrade separately from basic clock-provider availability.

## Test/build signals
- Build-time signal: this is a standalone platform driver with `core_initcall(rpm_smd_clk_init)` and `MODULE_DEVICE_TABLE(of, rpm_smd_clk_match_table)`, so it compiles only with SMD RPM support and the binding headers available.
- Runtime signal: probe emits `Error registering SMD clock driver` on fatal setup failures and logs a specific message if the helper ICC device registration fails.
- No dedicated tests are present; practical validation is successful scaling enablement, successful clock handoff, OF clock-provider registration, and the later appearance of the `icc_smd_rpm` device.
