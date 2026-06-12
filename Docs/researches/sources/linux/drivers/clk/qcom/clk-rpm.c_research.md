# Research: sources/linux/drivers/clk/qcom/clk-rpm.c

## Purpose
This file implements a Qualcomm RPM-backed clock controller for older RPM transports exposed through `struct qcom_rpm`. It wraps RPM-managed bus, XO buffer, and fixed clocks as common clock framework providers and publishes SoC-specific clock tables for msm8660, apq8064, and ipq806x families.

## Important APIs/data structures
- `struct clk_rpm`: per-clock state holding the RPM resource ID, XO offset, active-only flag, cached rate, enabled state, peer pointer, and RPM handle.
- `struct rpm_cc`: controller-private state containing the exported clock array, the cached XO buffer bitfield, and the XO mutex.
- `struct rpm_clk_desc`: SoC descriptor containing the clock pointer table and count.
- `clk_rpm_prepare()`, `clk_rpm_unprepare()`, `clk_rpm_set_rate()`: main CCF callbacks for rate-voted RPM clocks.
- `clk_rpm_xo_prepare()/unprepare()`: XO-buffer-specific callbacks that update a shared bitfield and send a single active-state write.
- `clk_rpm_fixed_prepare()/unprepare()`: simple on/off voting for fixed-rate resources.
- `clk_rpm_handoff()`: seeds the RPM state at probe so Linux can take ownership without dropping existing votes.
- `qcom_rpm_write()`: transport API used for active/sleep state votes.

## Control flow
- Macro families such as `DEFINE_CLK_RPM`, `DEFINE_CLK_RPM_XO_BUFFER`, and `DEFINE_CLK_RPM_FIXED` instantiate static clock objects and active-only peers.
- Probe starts in `rpm_clk_probe()`, fetches the parent RPM handle, picks the matching `rpm_clk_desc`, allocates `struct rpm_cc`, and wires the RPM handle plus controller pointer into every clock.
- Probe performs `clk_rpm_handoff()` for each populated clock entry before registration, then registers each `clk_hw`, then installs the OF clock provider.
- For normal rate-voted clocks, `prepare` computes the active and sleep votes for the clock and its peer, takes the max of both sides, converts branch clocks to boolean votes, then writes active and sleep state values.
- `unprepare` removes the local vote while preserving any peer vote.
- `set_rate` updates RPM only when the clock is already enabled; otherwise it just leaves the new cached rate for the next prepare path.
- XO-buffer clocks serialize through `rpm_cc.xo_lock`, update the shared `xo_buffer_value` bitmap, and write only the active state to `QCOM_RPM_CXO_BUFFERS`.

## Dependencies
- Linux common clock framework via `linux/clk-provider.h`.
- Qualcomm RPM transport from `linux/mfd/qcom_rpm.h`.
- DT binding indices from `dt-bindings/mfd/qcom-rpm.h` and `dt-bindings/clock/qcom,rpmcc.h`.
- Core kernel locking and device model helpers (`mutex`, platform driver, OF provider registration).

## Integration points
- Parent clocks are modeled against firmware names `pxo` and `cxo`, mapping to board clocks `pxo_board` and `cxo_board`.
- The driver exports clocks to device tree consumers through `devm_of_clk_add_hw_provider()`.
- Match data selects different clock tables per compatible string, so downstream consumers see SoC-specific indices while sharing one implementation.
- Active-only and sleep-capable peers are coupled internally; consumer-visible clock IDs map to either side of that pair.

## Risks
- Vote aggregation depends on peer state staying coherent; incorrect peer wiring would mis-program active or sleep rates.
- Rate rounding is delegated entirely to RPM, so the cached Linux rate may diverge from hardware if firmware rounds differently.
- XO buffers share one cached bitfield in software; missed writes or out-of-band firmware changes could desynchronize the bitmap.
- Probe fails hard if the parent RPM handle is absent or any handoff/register step fails, so initialization ordering is important.
- `clk_rpm_handoff()` intentionally skips some resources such as `PLL_4` and XO buffers; those exceptions are easy places for platform-specific regressions.

## Test/build signals
- Build-time signal: the file is a standalone platform driver with `core_initcall(rpm_clk_init)` and `MODULE_DEVICE_TABLE(of, rpm_clk_match_table)`, so successful compilation requires the Qualcomm RPM headers and clock binding IDs.
- Runtime signal: successful probe logs no explicit success message, but failure paths emit `Error registering RPM Clock driver`.
- There are no dedicated selftests in the file; validation is mainly probe success, correct OF clock-provider registration, and functional rate/enable behavior on RPM-backed consumers.
