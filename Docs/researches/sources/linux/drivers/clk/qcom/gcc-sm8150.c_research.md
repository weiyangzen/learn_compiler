# Research: sources/linux/drivers/clk/qcom/gcc-sm8150.c

## Purpose
This file implements the Global Clock Controller (GCC) driver for the Qualcomm SM8150 platform. Its main job is to describe the SoC clock tree, reset lines, and power domains in a form the common Qualcomm clock framework can register from device tree. The file is mostly declarative: it enumerates PLL roots, root clock generators (RCGs), branch gates, reset mappings, and GDSC power domains for major blocks such as PCIe, UFS, USB3, QUPv3, SDCC, EMAC, GPU, NPU, display, camera, and video.

## Important APIs And Data Structures
- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` define the root PLLs `gpll0`, `gpll7`, `gpll9`, plus the `gpll0_out_even` post-divider. These provide the top-level clock sources used by most downstream clocks.
- `struct parent_map` and `struct clk_parent_data` arrays (`gcc_parent_map_*`, `gcc_parents_*`) encode mux selector values and logical parent relationships for reusable source families.
- `struct freq_tbl` tables define legal output rates for each programmable source. Representative examples include EMAC, GP clocks, QSPI, QUPv3 serial engines, SDCC, TSIF, UFS, and USB clocks.
- `struct clk_rcg2` objects model programmable root clock generators. These are the rate-setting points for many subsystems and frequently use `CLK_SET_RATE_PARENT` so requests propagate toward PLL sources.
- `struct clk_branch` objects model gate-only or gate-plus-halt-checked branches. Some branches also expose hardware clock gating (`hwcg_reg`, `hwcg_bit`) or use `clk_branch_simple_ops` for paired hardware-controlled enable bits.
- `struct gdsc` instances represent power domains for PCIe, UFS card, UFS PHY, EMAC, and the two USB30 controllers.
- `struct qcom_reset_map gcc_sm8150_resets[]` maps dt-binding reset IDs to register offsets and, for a few entries, specific bits.
- `struct clk_regmap *gcc_sm8150_clocks[]` is the exported index table that binds dt-binding clock IDs from `qcom,gcc-sm8150.h` to the locally declared clock objects.
- `struct qcom_cc_desc gcc_sm8150_desc` packages clocks, resets, GDSCs, and the `regmap_config` for the shared Qualcomm clock controller helpers.
- Probe-time helper APIs are `qcom_cc_map`, `regmap_update_bits`, `qcom_cc_register_rcg_dfs`, and `qcom_cc_really_probe`.

## Control Flow
The file’s runtime path is short compared with its declaration volume:
1. Module init registers `gcc_sm8150_driver` with `subsys_initcall`.
2. Device-tree match on `"qcom,gcc-sm8150"` routes probing to `gcc_sm8150_probe`.
3. `gcc_sm8150_probe` maps the controller register space through `qcom_cc_map`.
4. Probe forces two MISC register writes at `0x4d110` and `0x71028` to disable the active `GPLL0` input path for NPU and GPU clocking.
5. Probe registers DFS-capable RCGs for the QUPv3 serial-engine source clocks via `qcom_cc_register_rcg_dfs`.
6. Probe calls `qcom_cc_really_probe`, which consumes `gcc_sm8150_desc` and publishes all clocks, resets, and power domains to the common clock framework and reset framework.

Control inside the declarations follows a repeated pattern:
- PLL or parent source definition.
- Optional frequency table for a programmable source.
- RCG definition that selects among parent maps and legal rates.
- Branch gate definition that consumes the source and exposes an enable bit plus halt-check behavior.
- Export through `gcc_sm8150_clocks[]`, and optional reset/GDSC exposure through companion tables.

## Dependencies
- Linux framework headers: `linux/clk-provider.h`, `linux/regmap.h`, `linux/reset-controller.h`, `linux/platform_device.h`, `linux/of.h`, `linux/module.h`, and common kernel helpers.
- Qualcomm clock framework headers in the same driver area: `common.h`, `clk-alpha-pll.h`, `clk-branch.h`, `clk-pll.h`, `clk-rcg.h`, `clk-regmap.h`, `reset.h`, and `gdsc.h`.
- Device-tree binding constants from `dt-bindings/clock/qcom,gcc-sm8150.h`. The array indexes in `gcc_sm8150_clocks[]`, `gcc_sm8150_resets[]`, and `gcc_sm8150_gdscs[]` depend on those constants staying aligned with the binding.
- Implicit runtime dependency on the shared Qualcomm clock-controller core that implements `qcom_cc_*` helpers and DFS registration.

## Integration Points
- Device tree integration occurs through the single compatible string `"qcom,gcc-sm8150"`.
- Clock consumers across the kernel reference these clocks by the binding IDs exported through `gcc_sm8150_clocks[]`.
- Reset consumers use the reset IDs exposed by `gcc_sm8150_resets[]`.
- Generic power domain users can attach to the GDSCs exported from `gcc_sm8150_gdscs[]`.
- QUPv3 serial engines are integrated specially through `gcc_dfs_clocks[]`, which enables dynamic frequency scaling registration for the serial-engine RCGs.
- Several branches explicitly forward rate changes to parent sources via `CLK_SET_RATE_PARENT`, so consumer rate requests can affect shared upstream PLL-derived sources.
- UFS-related blocks show paired software and hardware-controlled branches (`*_hw_ctl_clk`), which implies integration with storage controller hardware that can manage its own clock enable behavior after software sets up the parent tree.

## Risks
- The file is heavily table-driven, so index mismatches between the dt-binding header and `gcc_sm8150_clocks[]`/`gcc_sm8150_resets[]`/`gcc_sm8150_gdscs[]` would silently wire the wrong resource to consumers.
- Shared frequency tables and parent maps reduce duplication but make copy/paste mistakes easy to propagate across many similar clocks, especially QUPv3 serial-engine sources that differ mainly by register offset.
- Probe does not fail if DFS registration errors; it emits `dev_err_probe` but still proceeds into `qcom_cc_really_probe`. That preserves bring-up resilience, but it also means serial-engine DFS support can degrade without preventing the driver from binding.
- Manual `regmap_update_bits` writes in probe encode board-specific assumptions about GPU/NPU clock topology. If offsets or semantics differ on a derivative target, the mismatch would not be self-describing.
- Some branches intentionally use `BRANCH_HALT_SKIP` for external clocks such as UFS symbol clocks. That avoids false halt polling, but it reduces software visibility into whether those external paths are actually toggling.
- Hardware-controlled companion gates (`clk_branch_simple_ops` on `*_hw_ctl_clk`) can be easy to misunderstand during maintenance because the software-visible branch and the hardware-control bit live in the same register.
- Large `max_register` coverage (`0x9c040`) and many sparse register offsets mean accidental offset mistakes can remain syntactically valid while targeting the wrong hardware block.

## Test/Build Signals
- Build signal: the file is a normal kernel platform driver with explicit `MODULE_DEVICE_TABLE`, `MODULE_DESCRIPTION`, and `MODULE_LICENSE`, so it is expected to compile as part of the Qualcomm clock driver set when the corresponding Kconfig path is enabled.
- Structural signal: successful compilation requires all declared clock IDs, reset IDs, and GDSC IDs to exist in `qcom,gcc-sm8150.h`; missing or shifted binding constants would fail the designated initializers.
- Runtime signal: probe success depends on `qcom_cc_map` returning a valid regmap and `qcom_cc_really_probe` successfully registering the descriptor contents.
- Runtime signal: DFS support for QUPv3 clocks is explicitly attempted, so a boot log reporting `"Failed to register with DFS!"` indicates partial initialization even if the driver still binds.
- Runtime signal: the always-present descriptor tables for EMAC, PCIe, UFS, USB, QUPv3, SDCC, and media/display blocks imply typical bring-up validation should include consumer driver clock lookup and enable paths for those subsystems.
