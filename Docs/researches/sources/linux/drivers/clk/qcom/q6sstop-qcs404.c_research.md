# Research: sources/linux/drivers/clk/qcom/q6sstop-qcs404.c

## Purpose
This driver registers the QCS404 Q6SSTOP clock controller and a related TCSR clock region. It is unusual because one platform device exposes two register regions that must be probed separately: the main Q6SSTOP clock/reset block and a smaller TCSR clock gate block.

## Important APIs/data structures
- `struct clk_branch` instances for `lcc_*` clocks and `tcsr_lcc_csr_cbcr_clk`: the individual gate clocks exported from the two regions.
- `static struct regmap_config q6sstop_regmap_config`: reused for both register spaces, with the `name` field changed between probes.
- `static struct clk_regmap *q6sstop_qcs404_clocks[]` and `tcsr_qcs404_clocks[]`: separate lookup tables for the main CC and TCSR sub-blocks.
- `static const struct qcom_reset_map q6sstop_qcs404_resets[]`: single reset entry for the Q6SSTOP BCR.
- `static const struct qcom_cc_desc q6sstop_qcs404_desc` and `tcsr_qcs404_desc`: paired descriptors sharing the same regmap geometry.
- Runtime PM helpers: `devm_pm_runtime_enable()`, `devm_pm_clk_create()`, `pm_clk_add()`, and `pm_runtime_resume_and_get()`.

## Control flow
- The driver defines gate clocks for the Q6 subsystem fabric, AHBM/AHBS/AXIM paths, TCM slave path, sleep clock, and the TCSR CSR clock.
- `q6sstopcc_qcs404_probe()` enables runtime PM and creates a PM clock container, then adds the interface clock with `pm_clk_add(&pdev->dev, NULL)`.
- Probe resumes the device with `pm_runtime_resume_and_get()` before touching registers.
- The code first sets `q6sstop_regmap_config.name` to `"q6sstop_tcsr"` and calls `qcom_cc_probe_by_index(pdev, 1, &tcsr_qcs404_desc)`.
- It then switches the regmap name to `"q6sstop_cc"` and probes resource index `0` with `q6sstop_qcs404_desc`.
- On either failure path it drops the runtime PM reference with `pm_runtime_put_sync()`.

## Dependencies
- Qualcomm common clock helpers from `clk-regmap.h`, `clk-branch.h`, `common.h`, and `reset.h`.
- Runtime PM and PM-clock frameworks.
- Device-tree clock IDs from `dt-bindings/clock/qcom,q6sstopcc-qcs404.h`.

## Integration points
- Matches `compatible = "qcom,qcs404-q6sstopcc"`.
- Uses `qcom_cc_probe_by_index()` rather than plain `qcom_cc_probe()` because the platform device exposes two independent register ranges.
- Registers both clocks and a reset controller for the main Q6SSTOP region, and only clocks for the TCSR region.
- PM callbacks use `pm_clk_suspend`/`pm_clk_resume`, so suspend behavior depends on the PM clock framework state.

## Risks
- The probe relies on resource index ordering: index 1 must be the TCSR block and index 0 the main clock controller. A DT/resource mismatch would mis-map both descriptors.
- `q6sstop_regmap_config` is mutated at probe time; concurrent multi-device probing of the same driver could be fragile if the shared static config is ever reused in parallel contexts.
- `pm_clk_add(&pdev->dev, NULL)` assumes the interface clock can be found implicitly. That is concise but can hide integration mistakes until runtime.

## Test/build signals
- Build signal comes from the `qcom,q6sstopcc-qcs404.h` binding and normal platform-driver compilation.
- Runtime success requires PM runtime enablement, interface-clock acquisition, and successful registration of both register windows.
- There are no self-tests; verifying both the Q6 clocks and the TCSR clock appear to consumers is the main validation path.
