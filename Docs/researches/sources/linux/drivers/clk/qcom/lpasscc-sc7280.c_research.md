# Research: sources/linux/drivers/clk/qcom/lpasscc-sc7280.c

## Purpose
Implements the SC7280 LPASS clock controller for the top CC and QDSP6SS subblocks. It is a compact split-controller driver that conditionally registers the DSP-side clocks depending on pil mode.

## Important APIs/data structures
- `lpass_top_cc_lpi_q6_axim_hs_clk` is the lone top-CC branch clock exposed by the file.
- `lpass_qdsp6ss_core_clk`, `lpass_qdsp6ss_xo_clk`, and `lpass_qdsp6ss_sleep_clk` are the three DSP-side branch clocks.
- `lpass_cc_top_sc7280_desc` and `lpass_qdsp6ss_sc7280_desc` package the two resource-specific controller views.
- `lpass_regmap_config` is mutated at probe time to switch names and max-register windows between the two regions.

## Control flow
`lpass_cc_sc7280_probe()` enables runtime PM, creates PM clock handling, acquires the `"iface"` PM clock, resumes the device, optionally registers the QDSP6SS controller from resource index 0 when `qcom,adsp-pil-mode` is absent, then registers the top-CC controller from resource index 1. Error paths balance runtime-PM and destroy the PM clock helper.

## Dependencies
- Qualcomm branch-clock and common controller helpers.
- Runtime PM and PM clock support.
- Device tree property `qcom,adsp-pil-mode` to choose whether the DSP-side registration is skipped.

## Integration points
- Exposes one or two clock providers depending on pil mode.
- Uses separate resource indices for the QDSP6SS and top-CC register windows.
- Expects an `"iface"` clock to be available for PM-managed register access.

## Risks
- The same mutable `lpass_regmap_config` object is reused for both controller windows, so probe ordering is significant.
- QDSP halt checks intentionally use `BRANCH_HALT_SKIP` because LPASS reset state affects visibility; changing that would likely create false failures.
- The manual `pm_clk_destroy()` cleanup path is easy to break if probe logic expands.

## Test/build signals
- Successful build requires SC7280 LPASS binding IDs and PM clock support.
- Runtime validation should exercise both modes: with and without `qcom,adsp-pil-mode`.
- Probe success depends on `pm_runtime_resume_and_get()`, optional index-0 registration, required index-1 registration, and clean PM teardown on failures.
