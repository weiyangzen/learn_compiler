# Research: sources/linux/drivers/clk/qcom/gpucc-qcm2290.c

## Purpose
This driver registers the QCM2290 GPU clock controller, combining a Huayra PLL, GMU and GX graphics roots, several branch clocks, one reset, and CX/GX GDSCs. It also integrates runtime PM and PM clock helpers because the block depends on an external AHB clock during initialization.

## Important APIs/data structures
- `gpu_cc_pll0` is a `CLK_ALPHA_PLL_TYPE_HUAYRA_2290` PLL configured by `clk_huayra_2290_pll_configure()`.
- `gpu_cc_gmu_clk_src` and `gpu_cc_gx_gfx3d_clk_src` are the main `struct clk_rcg2` roots; the GX root selects among main, aux, and aux2 PLL outputs plus GCC parents.
- `gpu_cc_qcm2290_clocks`, `gpu_cc_qcm2290_resets`, `gpu_cc_qcm2290_gdscs`, and `gpu_cc_qcm2290_desc` define what gets exported to the common clock framework.
- Probe explicitly uses `devm_pm_runtime_enable()`, `devm_pm_clk_create()`, `pm_clk_add()`, and `pm_runtime_resume_and_get()` before touching registers.
- `gpu_gx_gdsc` carries `CLAMP_IO | AON_RESET | SW_RESET`, and `gpu_cx_gdsc` is modeled as a votable parent domain.

## Control flow
Static declarations build the PLL, parent maps, frequency tables, RCGs, branches, reset map, GDSCs, and the registration descriptor. `gpu_cc_qcm2290_probe()` maps the register block, enables runtime PM support, creates a PM clock container, adds the unnamed AHB clock dependency through `pm_clk_add()`, and resumes the device. Once the block is powered, it programs `gpu_cc_pll0`, forces `GPU_CC_GX_CXO_CLK` on through `regmap_update_bits()`, and calls `qcom_cc_really_probe()`. The function always executes `pm_runtime_put_sync()` before returning `0`, even after a registration failure, after logging an error message.

## Dependencies
- Standard clock, platform, regmap, runtime PM, and PM clock kernel APIs.
- Qualcomm clock helpers from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, and related regmap clock headers.
- GDSC and reset helpers.
- Device-tree bindings from `dt-bindings/clock/qcom,qcm2290-gpucc.h`.

## Integration points
- Device tree must provide `qcom,qcm2290-gpucc` and the parent clocks indexed by the DT enum, including the external GCC AHB and GPLL sources.
- PM clock integration implies the GPUCC device must own or access a usable AHB clock during probe.
- Graphics and GMU consumers bind to the exported GPUCC clock IDs, while power management stacks consume the CX and GX GDSCs.
- The single reset ID only models GX reset locally, so other resets must be outside this block or intentionally unmanaged here.

## Risks
- The probe returns `0` even when `qcom_cc_really_probe()` fails, because the failure path falls through to `return 0;`; that can mask registration errors from the platform bus.
- The PM-clock dependency is implicit through `pm_clk_add(&pdev->dev, NULL)`, so integration depends on the default device clock naming convention.
- Forcing `GPU_CC_GX_CXO_CLK` on with a raw register write is hardware-specific and bypasses higher-level clock API semantics.
- Runtime PM sequencing is mandatory here; if the device cannot be resumed, the whole GPUCC registration path fails early.

## Test/build signals
- Build signal: this file depends on both runtime PM and PM clock APIs in addition to the Qualcomm clock framework.
- Runtime signal: a healthy boot should show successful runtime resume, PLL programming, and descriptor registration for `qcom,qcm2290-gpucc`.
- The explicit error log string `"Failed to register display clock controller"` is a clue that failure reporting was copied or generalized and may not precisely describe GPUCC registration problems.
