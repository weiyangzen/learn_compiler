# Research: sources/linux/drivers/clk/qcom/turingcc-qcs404.c

## Purpose
This file implements the QCS404 Turing clock controller, covering a small set of always-on and subsystem fabric clocks for the Turing DSP wrapper and Q6 paths.

## Important APIs/data structures
- `struct clk_branch` gates for `turing_wrapper_aon_cbcr`, `turing_q6ss_ahbm_aon_cbcr`, `turing_q6ss_q6_axim_clk`, `turing_q6ss_ahbs_aon_cbcr`, and `turing_wrapper_qos_ahbs_aon_cbcr`.
- `static struct clk_regmap *turingcc_clocks[]`: dt-binding-indexed clock table.
- `static const struct regmap_config turingcc_regmap_config`: MMIO geometry with a `max_register` spanning the Turing block.
- `static const struct qcom_cc_desc turingcc_desc`: descriptor consumed by the common probe path.
- Runtime PM helpers and PM clock framework calls similar to `q6sstop-qcs404.c`.

## Control flow
- Probe starts in `turingcc_probe()`, which enables runtime PM, creates a PM clock container, and adds the implicit interface clock with `pm_clk_add(&pdev->dev, NULL)`.
- It resumes the device through `pm_runtime_resume_and_get()` before calling `qcom_cc_probe()`.
- On success, it drops the runtime PM reference with `pm_runtime_put()`.
- On failure, it uses `pm_runtime_put_sync()` before returning.
- Driver PM ops are defined with `SET_RUNTIME_PM_OPS(pm_clk_suspend, pm_clk_resume, NULL)`.

## Dependencies
- Qualcomm branch/regmap/common clock support and `reset.h`, though no reset lines are exported here.
- Device-tree bindings from `dt-bindings/clock/qcom,turingcc-qcs404.h`.
- Linux runtime PM and PM clock frameworks.

## Integration points
- Matches `compatible = "qcom,qcs404-turingcc"`.
- Provides clock gates used by the Turing wrapper and Q6 bus paths.
- Relies on runtime PM because the underlying interface clock must be available during register access.

## Risks
- As in the Q6SSTOP companion driver, `pm_clk_add(..., NULL)` is concise but can obscure interface-clock binding issues until runtime.
- Some gates use `clk_branch2_aon_ops` while one (`turing_q6ss_ahbm_aon_cbcr`) uses plain `clk_branch2_ops`; if hardware expectations differ, that distinction matters.
- The `reset.h` include is unused, which is harmless but indicates the file follows a broader Qualcomm CC template.

## Test/build signals
- Build signal is alignment with `qcom,turingcc-qcs404.h` and successful PM/runtime-PM compilation.
- Runtime validation is successful resume/probe and visibility of the five clocks to consumers.
- No self-tests are defined in the file.
