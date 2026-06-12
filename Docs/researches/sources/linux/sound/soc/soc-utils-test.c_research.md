# Research: sources/linux/sound/soc/soc-utils-test.c

## Purpose
KUnit coverage for ASoC clock calculation helpers in `soc-utils.c`, focused on `snd_soc_tdm_params_to_bclk()` and `snd_soc_params_to_bclk()`.

## Important APIs/Data Structures
The central fixture is `tdm_params_to_bclk_cases[]`, a table of rates, PCM formats, channel counts, optional TDM slot widths/counts, slot rounding multiples, and expected BCLK values. Test helpers build `struct snd_pcm_hw_params` with `_snd_pcm_hw_params_any()`, `params_set_format()`, and direct interval bounds.

## Control Flow
`test_tdm_params_to_bclk()` iterates all table rows, invokes the TDM helper, and also verifies that `slot_multiple == 1` matches `0` when no explicit multiple was provided. `test_snd_soc_params_to_bclk()` filters rows where only hardware params determine BCLK and compares the simpler helper.

## Dependencies
Depends on KUnit, ALSA PCM hw-params helpers, ASoC public utility APIs, and UAPI PCM format constants.

## Integration Points
Registered through `kunit_test_suites(&soc_utils_test_suite)` with suite name `soc-utils`.

## Risks
Coverage is table-driven and does not exercise invalid formats, overflow, or negative helper return paths.

## Test/Build Signals
Builds as a KUnit test module with GPL metadata. Passing KUnit results indicate stable BCLK math for common PCM, I2S-style rounding, and fixed TDM-slot cases.
