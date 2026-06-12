# Research: sources/linux/sound/soc/codecs/pcm186x.c

## Purpose
This file implements the shared ASoC codec driver for TI PCM186x universal audio ADCs. It provides controls, DAPM widgets/routes, DAI operations, power management, regmap paging, regulator handling, and variant selection for 2-channel and 4-channel members of the family.

## Important APIs/data structures
- `struct pcm186x_priv` stores the regmap, three supplies (`avdd`, `dvdd`, `iovdd`), `sysclk`, TDM offset, TDM mode, and clock-provider mode.
- `pcm1863_snd_controls` and `pcm1865_snd_controls` expose PGA capture volume controls; PCM1865 adds ADC2 controls.
- `pcm186x_adc_input_channel_sel[]` and related text/value arrays define DAPM mux selections for single-ended and differential input combinations.
- `pcm1863_dapm_widgets/routes` and `pcm1865_dapm_widgets/routes` model input pins, ADC muxes, and ADC power widgets.
- `pcm186x_dai_ops` implements `.set_sysclk`, `.set_tdm_slot`, `.set_fmt`, and `.hw_params`.
- `pcm186x_regmap` defines an 8-bit paged register map with volatile status/page registers and `REGCACHE_RBTREE`.
- `pcm186x_probe()` is exported for bus wrappers.

## Control flow
Bus-specific drivers create a regmap and call `pcm186x_probe()`. Probe allocates state, requests regulators, powers the device long enough to write the reset command to `PCM186X_PAGE`, powers it back down, then registers either the PCM1863-style or PCM1865-style component/DAI depending on the type. At stream setup, `set_fmt()` validates clock provider/consumer mode, non-inverted clocks, and I2S/left-justified/DSP formats; DSP formats enable TDM mode and program the TDM offset. `set_tdm_slot()` validates nonzero contiguous TX masks and stores a byte-clock offset. `hw_params()` programs word length, TDM channel selection, LRCLK duty mode, and, in provider mode, BCK/LRK dividers derived from `sysclk`, sample rate, channel count, and sample width. Bias transitions call `pcm186x_power_on()` when moving from OFF to STANDBY and `pcm186x_power_off()` when moving to OFF.

## Dependencies
The driver depends on ASoC component/DAI/DAPM APIs, ALSA PCM parameter helpers, regmap cache/range support, regulators, and register definitions from `pcm186x.h`. It is transport-neutral and is used by the SPI wrapper in this work item; an I2C wrapper may exist outside the listed subset but is not required to understand this file.

## Integration points
Bus wrappers integrate by passing a preconfigured regmap and device type to `pcm186x_probe()`. Machine drivers integrate via DAI format, sysclk, TDM slot, and hw_params calls. Device Tree or board data must provide the named supplies and route the codec pins/DAPM endpoints appropriately.

## Risks
Provider mode requires `set_sysclk()` before `set_fmt()` or `set_fmt()` returns `-EINVAL`. Divider computation does not explicitly guard against `div_bck == 0`, so invalid or too-low `sysclk` values can produce bad register writes. `set_fmt()` increments `tdm_offset` for DSP_A, so repeated format programming can accumulate offset unless the DAI setup sequence is controlled. Probe reset errors after regulator enable return without explicitly disabling supplies on the reset-write failure path.

## Test/build signals
Compile signals include successful export of `pcm186x_regmap` and `pcm186x_probe()` for wrappers. Runtime signals include regulator acquisition, reset write success, component registration, successful DAI setup for I2S and TDM cases, and suspend/resume-like bias transitions that sync the regcache after power restore.
