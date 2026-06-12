# Research: sources/linux/drivers/clk/qcom/gpucc-sc8280xp.c

## Purpose
This driver registers the SC8280XP GPU clock controller, a larger dual-PLL GPUCC block with hub clocks, GMU clocks, SMMU voting, and CX/GX power domains. It explicitly uses runtime PM during probe, which distinguishes it from simpler always-accessible GPUCC variants.

## Important APIs/data structures
- `gpu_cc_pll0` and `gpu_cc_pll1` are Lucid 5LPE PLLs configured during probe.
- `gpu_cc_sc8280xp_clocks` exports hub, GMU, CXO AON, sleep, and SMMU clocks plus the PLLs.
- `cx_gdsc` and `gx_gdsc` model the two power domains; GX includes `CLAMP_IO`, `RETAIN_FF_ENABLE`, and a `vdd-gfx` supply requirement.
- `gpu_cc_sc8280xp_desc` carries clocks and GDSCs but no resets.
- Probe uses runtime PM helpers: `devm_pm_runtime_enable()`, `pm_runtime_resume_and_get()`, and `pm_runtime_put()`.

## Control flow
Static declarations define the topology and descriptor. `gpu_cc_sc8280xp_probe()` first enables runtime PM and resumes the device so register access is valid. It maps the controller with `qcom_cc_map()`, programs both Lucid PLLs, and forces `GPU_CC_CB_CLK` and `GPU_CC_CXO_CLK` on. It then calls `qcom_cc_really_probe()` to register resources and drops the runtime PM reference before returning the probe status.

## Dependencies
- Linux runtime PM, clock framework, and regmap support.
- Qualcomm Lucid PLL, branch, RCG, divider, GDSC, and common CC helpers.
- Device-tree bindings from `dt-bindings/clock/qcom,gpucc-sc8280xp.h`.

## Integration points
- Device tree must expose `qcom,sc8280xp-gpucc` and the parent clock sources referenced by the firmware names and DT indices.
- Runtime PM integration means the device must have usable PM callbacks or generic power-domain support before probe runs.
- The `vdd-gfx` supply on `gx_gdsc` is an external regulator integration point.
- Consumers use exported clock IDs and the CX/GX power domains.

## Risks
- Runtime PM failures block all initialization; unlike always-on variants, probe cannot proceed if the GPUCC block cannot be resumed.
- No reset table is exported, so resets must be managed elsewhere.
- Forced-on `GPU_CC_CB_CLK` and `GPU_CC_CXO_CLK` are board-independent assumptions baked into the driver.
- The separate `vdd-gfx` supply requirement on GX means regulator integration bugs can manifest as clock-controller probe failures.

## Test/build signals
- Build signal: compilation requires runtime PM support in addition to Qualcomm CC pieces.
- Runtime signal: successful probe should include resume, PLL programming, always-on branch setup, registration, and PM reference release.
- The driver returns actual probe errors, unlike some other GPUCC files, so platform logs should accurately reflect runtime PM or mapping failures.
