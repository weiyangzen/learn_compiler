# Research: sources/linux/drivers/clk/qcom/gpucc-sm8750.c

## Purpose
Defines the SM8750 GPU clock controller. Compared with older GPUCC drivers, this file is more descriptor-driven and uses the common `qcom_cc_probe()` path with driver data for PLLs and critical CBCRs.

## Important APIs/data structures
- `struct clk_alpha_pll gpu_cc_pll0` plus `struct clk_alpha_pll_postdiv gpu_cc_pll0_out_even` define the only PLL tree used by this controller.
- `struct clk_rcg2 gpu_cc_gmu_clk_src` and `gpu_cc_hub_clk_src` provide selectable GMU and hub source rates.
- `struct clk_branch` entries publish AHB, GMU, hub, CX, GX, and memnoc gates.
- `struct gdsc gpu_cc_cx_gdsc` models the single CX power domain exported by this block.
- `struct qcom_cc_driver_data gpu_cc_sm8750_driver_data` supplies `alpha_plls` and a list of always-critical CBCR registers to the common probe path.
- `struct qcom_cc_desc gpu_cc_sm8750_desc` aggregates clocks, resets, GDSCs, RPM usage, and driver data.

## Control flow
The file statically defines all clocks, resets, GDSC metadata, and critical CBCR tables. `gpu_cc_sm8750_probe()` simply calls `qcom_cc_probe()` with `gpu_cc_sm8750_desc`; the common helper is responsible for mapping, PLL setup through `driver_data`, and registering the controller. Matching is limited to `"qcom,sm8750-gpucc"`.

## Dependencies
- Qualcomm common clock helper layers for Taycan ELU PLLs, post-dividers, branches, RCGs, and GDSCs.
- `pm_runtime.h` is included indirectly because the descriptor marks `.use_rpm = true`, so the common helper is expected to integrate with RPM-managed access.
- SM8750 DT binding clock IDs from `qcom,sm8750-gpucc.h`.

## Integration points
- Exports the clock set in `gpu_cc_sm8750_clocks[]`, including GMU, hub, CX, XO, measurement, memnoc, and PLL outputs.
- Exports resets for XO, GX, CX, GMU, CB, and fast hub blocks.
- Exports the CX GDSC only; GX handling is not represented as a local GDSC in this file.
- Marks several branch registers as critical so the common registration path keeps them enabled.

## Risks
- Probe behavior is partly hidden in common code; correctness depends on the `driver_data` contract being interpreted as intended.
- The parent-data array intentionally maps both odd and main outputs back to the same PLL HW in some cases, so reader assumptions about unique parents can be wrong.
- Because `.use_rpm = true`, platform integration failures may show up as access timeouts rather than simple mapping failures.

## Test/build signals
- Successful build requires the SM8750 GPUCC binding header and the Taycan ELU PLL support in the Qualcomm clock framework.
- Probe success is concentrated in `qcom_cc_probe()`, making runtime validation dependent on common-helper success and critical-clock handling.
- No dedicated tests exist in-file; expected validation is successful probe and stable operation of GMU/hub consumers.
