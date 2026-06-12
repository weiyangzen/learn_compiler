# Research: sources/linux/sound/soc/codecs/tscs42xx.c

## Purpose

This file implements the ASoC codec driver for Tempo Semiconductor TSCS42xx devices. It handles I2C regmap setup, PLL programming from a selected external clock, playback/capture DAI configuration, DAPM power for headphone/speaker/ADC paths, coefficient RAM caching and flushing for DSP effects, and a large set of ALSA controls for volumes, EQ, CLE, effects, and multiband compression.

## Important APIs/Data Structures

- `struct tscs42xx` stores audio parameters, coefficient RAM cache and sync state, PLL lock, regmap, selected sysclk, and source ID.
- `struct coeff_ram_ctl` pairs a coefficient RAM address with a bytes-control descriptor.
- `tscs42xx_regmap` marks coefficient access/status and PLL status registers as volatile or precious and enables RBTREE cache plus multi-write.
- `write_coeff_ram()` writes 24-bit coefficients through address and write-data registers after polling `R_DACCRSTAT`.
- `pll_ctls[]` maps supported input clock frequencies to 13 register settings used by `set_pll_ctl_from_input_freq()`.
- `tscs42xx_dai_ops` implements `hw_params`, `mute_stream`, `set_fmt`, and `set_bclk_ratio`.
- `soc_codec_dev_tscs42xx` registers controls, DAPM widgets/routes, and component probe.

## Control Flow

I2C probe allocates state, searches for a valid clock named `"xtal"`, `"mclk1"`, or `"mclk2"`, initializes regmap, initializes normalized coefficient cache values, validates the device ID, resets the device, registers a small regmap patch to share DAC BCLK/LRCLK, initializes mutexes, and registers the component and DAI.

Component probe calls `set_sysclk()`, which writes PLL reference source selection based on the chosen clock and applies the table-driven PLL register settings for that clock rate. DAPM PLL events power the proper audio PLL for the active sample-rate family and wait for lock. DAC/Class-D DAPM events flush the coefficient RAM cache on first power-up or after coefficient controls change.

`hw_params()` programs sample width and sample rate. Sample rate setup maps accepted rates to DAC/ADC base-rate and multiplier fields and stores the current rate for later PLL power decisions. DAI format supports only codec clock-provider mode. BCLK ratio setup accepts 32, 40, or 64 and writes both DAC and ADC clock ratio fields. Mute callbacks separately mute/unmute DAC or ADC based on stream direction.

## Dependencies

The driver depends on I2C, regmap, common clock framework, mutexes, ASoC/DAPM, PCM params, TLV controls, and extensive register definitions from `tscs42xx.h`, which is included but not part of this work item. It expects one of the named clock inputs to be available.

## Integration Points

Machine drivers use DAI `"tscs42xx-HiFi"` for symmetric stereo playback/capture from 8 kHz to 96 kHz and formats S16, S20_3LE, S24_LE, or S32_LE. They must provide a supported `xtal`, `mclk1`, or `mclk2` clock frequency listed in `pll_ctls[]`, configure codec provider mode, and may set BCLK ratio. DAPM endpoints include headphone, speaker, line inputs, analog/digital mic, and capture routes. User space sees coefficient byte controls for DSP blocks and many scalar/enum controls for processing.

## Risks

PLL input frequency support is table-driven; unsupported clock rates fail probe or sysclk setup. `sample_rate_to_pll_freq_out()` omits 24 kHz even though `setup_sample_rate()` supports it, so DAPM PLL power-up for 24 kHz can fail. Coefficient RAM writes poll without sleeping, which may spin for slow hardware. Coefficient controls can flush immediately only if PLLs are locked; otherwise they defer until DAC power-up, making state timing important. DAI format rejects consumer mode entirely because it requires always-on frame clock.

## Test/Build Signals

Build signals include successful compilation with `tscs42xx.h` definitions. Runtime validation should cover probe with each supported clock source, device ID validation, PLL lock for 44.1 kHz and 48 kHz families, playback/capture hw_params across supported rates and widths, BCLK ratios 32/40/64, coefficient control writes before and during DAC power, and DAPM power for headphone, speaker, mic bias, digital mic, and ADC paths.
