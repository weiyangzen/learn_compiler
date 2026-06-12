# Research: sources/linux/drivers/clk/qcom/lpasscc-sdm845.c

## Purpose
Implements the SDM845 LPASS clock controller as two simple subcontrollers: an always-on LPASS CC view and a QDSP6SS view.

## Important APIs/data structures
- `lpass_q6ss_ahbm_aon_clk` and `lpass_q6ss_ahbs_aon_clk` are the two always-on LPASS CC branch clocks.
- `lpass_qdsp6ss_core_clk`, `lpass_qdsp6ss_xo_clk`, and `lpass_qdsp6ss_sleep_clk` are the DSP-side clocks.
- `lpass_cc_sdm845_desc` and `lpass_qdsp6ss_sdm845_desc` describe the two controller windows.
- `lpass_regmap_config` is reused and renamed between the two probe steps.

## Control flow
`lpass_cc_sdm845_probe()` first sets the regmap name to `"cc"` and registers the LPASS CC view from resource index 0 using `qcom_cc_probe_by_index()`. It then switches the regmap name to `"qdsp6ss"` and registers the DSP-side view from resource index 1. The driver is registered through `subsys_initcall()`.

## Dependencies
- Qualcomm branch-clock and common controller helpers.
- DT binding clock IDs from `qcom,lpass-sdm845.h`.
- Two MMIO resources corresponding to the two subcontroller windows.

## Integration points
- Exposes two related providers from one node hierarchy: a small AON-style LPASS clock set and a DSP-side clock set.
- Uses `BRANCH_HALT_SKIP` for the DSP clocks because reset state prevents reliable halt observation.
- Depends entirely on common helper registration for mapping and provider publication.

## Risks
- The shared mutable regmap config means probe order matters.
- The driver assumes both resource windows exist and are ordered as expected.
- There is no runtime-PM protection here, so platform integration must guarantee safe direct access during probe.

## Test/build signals
- Build success requires the SDM845 LPASS DT binding and branch-clock helpers.
- Runtime validation is straightforward: successful index-0 and index-1 registration.
- A practical functional signal is whether DSP consumers can acquire XO, sleep, and core clocks after LPASS reset release.
