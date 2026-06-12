# Research: sources/linux/sound/soc/codecs/cs42xx8.c

## Purpose

This file implements the shared ALSA SoC codec core for Cirrus Logic CS42448 and CS42888 multi-channel codecs. It handles controls, DAPM routing, DAI format and clock programming, variant-specific ADC count, reset/supplies/clock management, regmap configuration, common probe, and runtime PM.

## Important APIs and Data Structures

- `struct cs42xx8_priv` stores supplies, variant data, regmap, MCLK, master/slave and TDM state, sysclk, playback channel count, optional reset GPIO, and stored playback/capture rates.
- `struct cs42xx8_driver_data` is supplied by transport glue and distinguishes CS42448 from CS42888 by name and ADC count.
- `cs42xx8_snd_controls` plus `cs42xx8_adc3_snd_controls` expose DAC/ADC volume, invert, high-pass, de-emphasis, single-ended, soft-ramp, automute, and mute controls.
- `cs42xx8_dapm_widgets/routes` plus ADC3 extensions model four DACs and two or three stereo ADCs.
- `cs42xx8_ratios` maps MCLK ranges and functional-mode ratios for single, double, and quad speed.
- `cs42xx8_regmap_config`, `cs42448_data`, `cs42888_data`, `cs42xx8_probe()`, and `cs42xx8_pm` are exported for bus drivers.

## Control Flow

The common probe validates the supplied regmap, allocates private data, sets reset low, gets MCLK and supplies, enables supplies, waits for reset completion, validates chip ID, sets DAI name and capture channel count from variant data, registers the component/DAI, switches regcache cache-only, and disables supplies before returning. Component probe adds ADC3 controls/routes for three-ADC variants and mutes all DACs. DAI format setup writes interface format fields, records master/slave and TDM state, rejects unsupported TDM master mode, and handles clock inversion. `hw_params()` records rates, derives sysclk/sample-rate ratios for playback or capture, chooses functional mode and MFreq, validates TDM constraints, and writes `CS42XX8_FUNCMOD`. `hw_free()` clears the stored stream rate and returns that side to auto functional mode. Runtime PM resumes by enabling MCLK and supplies, syncing regcache, and suspends by cache-onlying regmap, disabling supplies, asserting reset, and disabling MCLK.

## Dependencies

The file depends on clocks, GPIO descriptors, regulators, runtime PM, regmap, ASoC, DAPM, TLV controls, and PCM parameter helpers. Register definitions and exported declarations come from `cs42xx8.h`.

## Integration Points

Bus-specific drivers call `cs42xx8_probe()` with a regmap and variant data. `cs42xx8-i2c.c` uses the exported regmap config, variant data, and PM ops. Machine drivers bind to a DAI whose name is set to `"cs42448"` or `"cs42888"` and whose capture channel count depends on the variant's ADC count.

## Risks

`cs42xx8_dai` is a static global whose name and capture channel max are modified in probe, so multiple differently configured instances could interfere. Clock and rate acceptance is ratio-table driven and sensitive to both playback and capture rates stored in private state. TDM mode is slave-only and disallows ADC quad-speed capture. Common probe disables supplies after component registration and relies on runtime PM to restore hardware and regcache correctly.

## Test and Build Signals

Build should validate exported symbols used by the I2C glue. Runtime tests should cover both CS42448 and CS42888 variant data, reset GPIO polarity, supply and MCLK acquisition, chip-ID revision logging, ALSA channel counts, DAI formats including I2S/left/right-justified and DSP_A TDM, rates from 8 kHz to 192 kHz, mute behavior based on playback channel count, and runtime suspend/resume regcache sync.
