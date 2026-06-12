# Research: sources/linux/drivers/clk/qcom/gcc-sm6125.c

## Purpose

This file defines the Qualcomm Global Clock Controller driver for SM6125. It models the SoC clock tree, selected reset lines, and multiple GDSCs, then registers that description with the shared Qualcomm clock-controller framework so peripheral drivers can request clocks and power resources by dt-binding ID.

## Important APIs and Data Structures

- `struct clk_alpha_pll` instances represent the root GPLL outputs exposed by this SoC variant. Unlike `sm6115`, several derived outputs are expressed as `struct clk_fixed_factor` clocks, such as `gpll0_out_aux2`, `gpll0_out_main`, and the main outputs for `gpll6` through `gpll9`.
- `struct parent_map` and `struct clk_parent_data` arrays encode the selectable parents for each programmable source. The file uses many parent groups to cover camera, QUPV3, SDCC, UFS, USB, voltage-sensor, and general-purpose clocks.
- `struct freq_tbl` and `struct clk_rcg2` encode programmable source clocks. The camera subsystem is especially rich here, with separate RCGs for CSI, CCI, CPP, JPEG, MCLK, VFE, and sensor-related paths.
- `struct clk_branch` instances gate nearly all consumer-visible clocks. The per-branch halt-check mode documents whether the hardware is polled directly, delayed, vote-based, or skipped.
- `struct gdsc` models power domains for USB3, UFS PHY, multiple camera blocks, camera CPP, and several vote-only MMU-related domains.
- `struct qcom_reset_map` provides reset-controller exposure for USB, UFS, QUSB2 PHYs, and the CAMSS microcontroller block.
- `struct clk_hw *gcc_sm6125_hws[]` exports fixed-factor clocks that are plain `clk_hw` objects rather than `clk_regmap`-backed clocks. This is an integration difference from the main `gcc_sm6125_clocks[]` regmap-backed table.
- `struct qcom_cc_desc` gathers the clock arrays, hardware-only clocks, reset mappings, GDSCs, and regmap configuration into the descriptor used by the common helper code.

## Control Flow

The module is registered via `subsys_initcall`, which installs a `platform_driver` for the `"qcom,gcc-sm6125"` compatible string.

`gcc_sm6125_probe()` executes the meaningful runtime sequence:

1. `qcom_cc_map()` maps the controller registers into a regmap using `gcc_sm6125_desc`.
2. A probe-time `regmap_update_bits()` disables the GPLL0 active input to the video block through a miscellaneous register at `0x80258`.
3. Four `regmap_update_bits()` calls set DUAL_EDGE mode for the camera MCLK RCGs so MND divider mode is usable.
4. `qcom_cc_register_rcg_dfs()` registers DFS support for twelve QUPV3 serial-engine RCGs spanning both wrapper 0 and wrapper 1.
5. `qcom_cc_really_probe()` performs the final registration of clocks, resets, and power domains.

The rest of the file is declarative clock topology. After registration, rate changes and prepare/enable calls are handled through the common clock framework using the parent selections, frequency tables, fixed-factor relationships, and branch gates defined here.

## Dependencies

- Linux subsystems: platform devices, OF matching, regmap, common clock framework, and reset controller support.
- Qualcomm-specific helpers from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Device-tree ABI from `<dt-bindings/clock/qcom,gcc-sm6125.h>`, which must stay aligned with the exported clock/reset indices.
- Firmware-visible parent sources such as `"bi_tcxo"` for the root PLL inputs.

## Integration Points

- Device tree integration is through the `"qcom,gcc-sm6125"` compatible string in `gcc_sm6125_match_table`.
- Peripheral drivers integrate by requesting clock IDs from the SM6125 dt-binding header; the file exports clocks for camera, QUPV3 serial engines on two wrappers, SD/eMMC, UFS, USB3, GPU, display, security engine, VS control, and power/voltage-sensor related blocks.
- `gcc_sm6125_hws[]` is a distinct integration path for fixed-factor outputs that are not stored in the regmap-backed `clk_regmap` array.
- The camera subsystem has extra probe-time hardware programming for MCLK DUAL_EDGE behavior, so integration is not purely data-driven: camera consumers implicitly depend on this initialization.
- DFS support spans twelve QUPV3 RCGs, indicating active integration with dynamic serial-engine frequency scaling across both QUPV3 wrappers.

## Risks

- This file mixes `clk_regmap` objects and standalone `clk_hw` fixed-factor clocks. Indexing mistakes between `clks` and `clk_hws` would be easy to introduce and hard to spot without runtime consumer testing.
- The probe-time register pokes are magic-offset programming with minimal local documentation. If those offsets or bit meanings are wrong for a derivative target, video or camera behavior can regress even though basic probe succeeds.
- As with other large GCC drivers, the parent maps and frequency tables encode hardware policy in raw constants; subtle mistakes can produce incorrect rates without obvious compile-time failures.
- The camera subsystem has a wide surface area in this file. Small changes can impact multiple pipelines such as CSI, VFE, JPEG, CPP, or sensor master clocks.
- Halt-check modes like `BRANCH_HALT_SKIP` on some PHY-facing clocks reduce observability and can hide enable/disable sequencing faults.

## Test/Build Signals

- Build-time signals include typed static initializers, `ARRAY_SIZE`-based descriptor counts, and the explicit `clk_hws` registration path. API drift in the Qualcomm helper layer or dt-binding mismatch should surface as compile-time breakage.
- Runtime probe failures are visible through direct returns from `qcom_cc_map()` and `qcom_cc_register_rcg_dfs()`. The `regmap_update_bits()` calls are not checked explicitly, so failures there would depend on regmap internals surfacing an error elsewhere.
- The file has no embedded tests. Validation is therefore indirect: correct platform binding, successful clock registration, and healthy behavior in camera, QUPV3, UFS, USB3, GPU, display, and storage consumers.
- The large amount of static topology means regression testing should focus on representative consumer bring-up rather than only module load success, because many errors would appear only when specific clock branches or rate tables are exercised.
