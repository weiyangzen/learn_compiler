# Research: sources/linux/drivers/clk/qcom/lpasscorecc-sc7180.c

## Purpose
Implements the SC7180 LPASS core clock controller and a related LPASS HM power-domain controller. The file manages a PLL-backed LPASS core clock tree plus separate GDSC-only registrations for core HM and audio HM blocks.

## Important APIs/data structures
- `lpass_core_cc_sc7180_clocks[]` exports the LPASS core clocks, including the digital PLL, external MCLK, LPAIF clocks, and sysnoc path.
- `lpass_pdc_hm_gdsc`, `lpass_audio_hm_gdsc`, and `lpass_core_hm_gdsc` define three distinct power domains grouped into two descriptor views.
- `lpass_setup_runtime_pm()` centralizes autosuspend, `"iface"` PM clock acquisition, and initial runtime resume.
- `lpass_core_cc_sc7180_desc`, `lpass_core_hm_sc7180_desc`, and `lpass_audio_hm_sc7180_desc` split the same source into separate provider roles.
- The PLL is configured via `clk_fabia_pll_configure()`.

## Control flow
`lpass_core_cc_sc7180_probe()` uses the runtime-PM helper, registers the audio HM GDSCs from resource index 1, maps the core CC registers, force-enables `LPASS_AUDIO_CORE_SYSNOC_SWAY_CORE_CLK`, writes a couple of raw PLL setup registers, configures the Fabia PLL, and registers the core clock controller with `qcom_cc_really_probe()`. `lpass_hm_core_probe()` uses the same PM helper but only registers the core HM GDSC set from resource index 0. Two platform drivers are registered during `subsys_initcall()`.

## Dependencies
- Qualcomm clock framework for Fabia PLLs, branches, RCGs, GDSCs, and common controller helpers.
- Runtime PM and PM clock helpers.
- SC7180 LPASS DT bindings for clocks and GDSCs.

## Integration points
- Exposes one full clock provider and two GDSC-only provider views from related LPASS hardware.
- Uses two separate MMIO resource indices to reach the HM and audio-HM blocks.
- Depends on `"iface"` PM clock and autosuspend behavior for safe access.

## Risks
- The file mixes direct regmap writes, forced branch enablement, and common-helper registration, which raises maintenance risk.
- Shared mutable regmap config and multiple platform drivers mean ordering assumptions exist across probe paths.
- A failure after the audio-HM registration but before the core-CC registration leaves partial subsystem bring-up.

## Test/build signals
- Build success requires Fabia PLL support and SC7180 LPASS binding headers.
- Runtime validation should separately cover `sc7180-lpasscorecc` and `sc7180-lpasshm` compatibles.
- Successful probe should show PM resume, optional GDSC registration, PLL configuration, and common clock registration without autosuspend imbalance.
