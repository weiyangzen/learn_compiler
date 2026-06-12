# Research: sources/linux/drivers/clk/qcom/gpucc-sa8775p.c

## Purpose
This driver registers the SA8775P GPU clock controller and also supports the closely related QCS8300 variant. It exposes two Lucid Evo PLLs, a broad set of FF, GMU, hub, XO, CB, and interconnect clocks, reset lines, and CX/GX GDSCs for high-end GPU complex bring-up.

## Important APIs/data structures
- `gpu_cc_pll0` and `gpu_cc_pll1` are Lucid Evo PLLs configured at probe time.
- Multiple `struct clk_rcg2` roots organize FF, GMU, hub, XO, and divider-derived clock trees; the file exposes a wide set of branch clocks on top.
- `gpu_cc_sa8775p_clocks` is notable because two entries are initialized to `NULL` and patched in only for the QCS8300-compatible variant.
- `cx_gdsc` and `gx_gdsc` model the two power domains; both retain flip-flops, and GX uses `AON_RESET` with a `gdsc_gx_do_nothing_enable` callback.
- `gpu_cc_sa8775p_resets` covers ACD, CB, CX, hub, FF, GFX3D AON, GMU, GX, and XO resets.

## Control flow
The driver declares the full clock topology and descriptor statically. `gpu_cc_sa8775p_probe()` maps the register space with `qcom_cc_map()`, then checks whether the bound device is `qcom,qcs8300-gpucc`. On that variant it mutates `gpu_cc_pll0_config` to a different PLL rate and fills in the previously missing `GPU_CC_CX_ACCU_SHIFT_CLK` and `GPU_CC_GX_ACCU_SHIFT_CLK` slots in the clock table. After any variant fixups it configures both PLLs with `clk_lucid_evo_pll_configure()` and calls `qcom_cc_really_probe()` to publish the resources.

## Dependencies
- Standard clock-provider and regmap APIs.
- Qualcomm common clock framework plus alpha PLL, branch, RCG, divider, and GDSC helpers.
- Reset support.
- Device-tree bindings come from `dt-bindings/clock/qcom,qcs8300-gpucc.h`, even though the driver also matches `qcom,sa8775p-gpucc`.

## Integration points
- Device tree may bind either `qcom,sa8775p-gpucc` or `qcom,qcs8300-gpucc`; variant detection affects both PLL programming and exported clocks.
- Downstream GPU and GMU components consume the many GPUCC clock IDs through the shared QCS8300 dt-binding namespace.
- Reset consumers integrate with the broad BCR table, and power management integrates with CX/GX GDSCs.
- The clock descriptor is mutable during probe, so any consumer assumptions about the table are variant-dependent.

## Risks
- The probe mutates static global data (`gpu_cc_pll0_config` and `gpu_cc_sa8775p_clocks`) based on compatibility. That is acceptable for single-instance systems but would be unsafe if multiple heterogeneous instances could bind concurrently.
- The file uses one dt-binding header for two compatibles, so semantic drift between SA8775P and QCS8300 resources would be easy to hide.
- Missing accumulative shift clocks on the base table suggest variant differences are encoded manually rather than structurally.
- There is no extra validation after mutating the table, so a wrong compatible could silently expose the wrong resources.

## Test/build signals
- Build signal: the driver is a conventional platform module with `MODULE_DESCRIPTION("SA8775P GPUCC driver")`.
- Runtime signal: successful binding depends on compatibility-specific mutations happening before PLL configuration and registration.
- The presence of two match-table entries and explicit `of_device_is_compatible()` logic is the main signal that hardware variant coverage is part of this file’s responsibility.
