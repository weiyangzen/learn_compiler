# Research: sources/linux/drivers/clk/qcom/gpucc-sm8350.c

## Purpose
This driver implements the SM8350 GPU clock controller. It covers dual Lucid PLLs, hub and GMU clock roots, QDSS-facing clocks, MND graphics branches, reset lines, and CX/GX GDSCs for a complex flagship GPU block.

## Important APIs/data structures
- `gpu_cc_pll0` and `gpu_cc_pll1` are local Lucid PLLs configured during probe.
- `gpu_cc_sm8350_clocks` exports a wide surface including CB, QDSS AT/TRIG/TSCTR, hub, MND1X graphics, SMMU vote, and PLL clocks.
- `gpu_cc_sm8350_resets` covers ACD, CB, CX, FAST_HUB, GFX3D AON, GMU, GX, and XO resets.
- `gpu_cx_gdsc` and `gpu_gx_gdsc` model the power domains; GX uses `CLAMP_IO | AON_RESET | POLL_CFG_GDSCR`.
- `gpu_cc_sm8350_desc` bundles the clocks, resets, and GDSCs for registration.

## Control flow
The file declares the full topology statically. `gpu_cc_sm8350_probe()` maps the controller and, if mapping fails, logs a specific error message. It then programs both Lucid PLLs and calls `qcom_cc_really_probe()` with no extra workaround writes. The driver binds only to `qcom,sm8350-gpucc`.

## Dependencies
- Linux `clk.h`, platform, module, regmap, and error helpers.
- Qualcomm Lucid PLL, branch, divider, mux, RCG, GDSC, reset, and common CC support.
- Device-tree bindings from `dt-bindings/clock/qcom,gpucc-sm8350.h`.

## Integration points
- Consumers use a wide set of exported QDSS, hub, GMU, and MND clock IDs.
- Reset and power-domain consumers integrate through the descriptor tables.
- The lack of variant-specific branching simplifies integration relative to SM8450 or SA8775P.
- The presence of QDSS clocks ties the GPUCC block into trace/debug infrastructure, not just graphics execution.

## Risks
- The file’s breadth means parent-map or branch mistakes could affect both functional and debug clocking.
- No explicit always-on branch or wake/sleep workaround is applied locally; if hardware needs one, it must come from defaults or be missing.
- There is no runtime PM handling, so accessibility assumptions remain implicit.
- Debug-oriented clocks can be easy to neglect in testing even though they are exported here.

## Test/build signals
- Build signal: conventional platform module with GPL v2 licensing and an explicit probe-time error log for mapping failures.
- Runtime signal: correct operation depends on dual PLL configuration and successful descriptor registration.
- The inclusion of QDSS-related clocks suggests validation should include trace/debug clients when possible.
