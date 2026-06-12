# Research: sources/linux/drivers/clk/qcom/nwgcc-nord.c

## Purpose
This file implements the Nord NWGCC clock controller, covering a display/camera/EVA/GPU/video-focused subset of clocks and resets. It packages one local GPLL, two programmable GP clocks, many branch gates, and a list of critical always-on CBCRs into a normal Qualcomm platform clock-controller driver.

## Important APIs/data structures
- `struct clk_alpha_pll nw_gcc_gpll0` and `struct clk_alpha_pll_postdiv nw_gcc_gpll0_out_even`: define the local Lucid OLE PLL and even post-divider.
- `struct clk_rcg2 nw_gcc_gp1_clk_src` and `nw_gcc_gp2_clk_src`: shared programmable root clock generators with explicit frequency tables.
- `struct clk_branch ...`: the bulk of the file, representing camera/display trigger clocks, GPU/GPU2 paths, AXI interfaces, and voting clocks.
- `static struct clk_regmap *nw_gcc_nord_clocks[]`: binds dt-binding clock IDs to concrete clock objects.
- `static const struct qcom_reset_map nw_gcc_nord_resets[]`: reset offsets for camera, display, DPRX, EVA, GPU, and video blocks.
- `static u32 nw_gcc_nord_critical_cbcrs[]`: CBCR offsets that the generic CC core should keep enabled.
- `static struct qcom_cc_driver_data nw_gcc_nord_driver_data`: supplies the critical-clock list to the common Qualcomm probe path.
- `static const struct qcom_cc_desc nw_gcc_nord_desc`: top-level descriptor consumed by `qcom_cc_probe()`.

## Control flow
- Static initialization builds the PLL, its post-divider, parent maps, RCG frequency tables, and a large branch-clock table.
- Probe is intentionally thin: `nw_gcc_nord_probe()` directly calls `qcom_cc_probe(pdev, &nw_gcc_nord_desc)`.
- The descriptor provides regmap geometry, clock table, reset table, and driver data.
- The common Qualcomm probe path is therefore responsible for MMIO mapping, clock registration, reset-controller registration, and forcing the listed critical CBCRs on.
- Registration is via `module_platform_driver()`, so there is no extra init ordering logic beyond normal module/platform registration.

## Dependencies
- Qualcomm clock primitives from `clk-alpha-pll.h`, `clk-branch.h`, `clk-pll.h`, `clk-rcg.h`, `clk-regmap*.h`, `common.h`, and `reset.h`.
- Device-tree clock IDs from `dt-bindings/clock/qcom,nord-nwgcc.h`.
- Standard platform/regmap/kernel module infrastructure.

## Integration points
- Matches `compatible = "qcom,nord-nwgcc"`.
- Supplies clocks used by camera, display, GPU, EVA, DP RX, and video subsystems on Nord.
- Depends on the generic Qualcomm CC core to honor `driver_data.clk_cbcrs`, which is how the file preserves required interface/XO clocks for several domains.
- Reset IDs exposed here must stay synchronized with downstream consumers and the dt-bindings header.

## Risks
- Most functionality is declarative, so indexing mistakes between the binding header and `nw_gcc_nord_clocks[]` or `nw_gcc_nord_resets[]` are the main maintenance hazard.
- Critical CBCR offsets are raw register addresses; if the hardware definition changes and the list is not updated, essential interface or XO clocks may stop being force-enabled.
- The file declares a local PLL and post-divider but leaves all sequencing to the shared CC layer; any mismatch between expected driver-data handling and the common code would surface at probe time.

## Test/build signals
- Build integrity depends on `dt-bindings/clock/qcom,nord-nwgcc.h` matching the array layout.
- The file compiles as a standard platform driver with `module_platform_driver()`.
- There are no explicit tests; probe success and downstream clock consumers in camera/display/GPU/video blocks are the primary runtime validation signals.
