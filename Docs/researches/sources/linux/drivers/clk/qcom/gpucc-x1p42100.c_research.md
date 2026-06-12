# Research: sources/linux/drivers/clk/qcom/gpucc-x1p42100.c

## Purpose
Provides the GPU clock controller for X1P42100. It exposes GPU clocks, resets, and CX/GX power domains, and wraps registration in runtime-PM so the register block is powered when accessed.

## Important APIs/data structures
- Two Lucid OLE PLLs, `gpu_cc_pll0` and `gpu_cc_pll1`, are configured with `clk_lucid_ole_pll_configure()`.
- `gpu_cc_x1p42100_clocks[]` exports AHB, CRC, FF, GMU, hub, gfx3d MND, XO, memnoc, and sleep clocks.
- `gpu_cc_cx_gdsc` and `gpu_cc_gx_gdsc` represent the two GPU power domains; GX uses `gdsc_gx_do_nothing_enable`.
- `gpu_cc_x1p42100_resets[]` maps nine reset IDs, including ACD, CB, CX, fast hub, FF, GFX3D AON, GMU, GX, and XO.
- `gpu_cc_x1p42100_desc` is the final descriptor passed into common Qualcomm registration.

## Control flow
The file statically declares parents, clocks, resets, and GDSCs. `gpu_cc_x1p42100_probe()` enables runtime PM, resumes the device, maps registers, programs both PLLs, force-enables the CB, CXO_AON, and DEMET branches with `qcom_branch_set_clk_en()`, then calls `qcom_cc_really_probe()`. It finally releases the runtime-PM reference regardless of probe result.

## Dependencies
- Qualcomm clock framework pieces for alpha PLLs, RCGs, branches, GDSCs, and reset registration.
- Runtime-PM infrastructure for accessing the register block safely during probe.
- X1P42100 GPUCC DT binding IDs from the included header.

## Integration points
- Exposes the full GPUCC clock table to consumers through the common provider registration path.
- Exposes reset and power-domain handles for GPU subblocks.
- Consumes parent clocks via DT indexes for TCXO and GPLL0.
- Depends on platform PM integration because probe explicitly acquires and releases runtime power.

## Risks
- The driver manually keeps several branches enabled; if those register offsets diverge from hardware or future tables, bring-up may partially work but remain unstable.
- PM-reference balancing is explicit in the probe path, so future edits must preserve the `pm_runtime_put()` paths on all failures.
- `gpu_cc_gx_gdsc` lacks the richer reset metadata used by some sibling GPU drivers, which may matter if hardware behavior changes.

## Test/build signals
- Successful compilation requires the Qualcomm GPUCC headers and runtime-PM support.
- Runtime validation should show successful PM enable/resume, register mapping, PLL configuration, and common probe completion.
- The always-enabled branch setup provides a signal during bring-up: failures after these writes may indicate descriptor or PM issues rather than early register-access problems.
