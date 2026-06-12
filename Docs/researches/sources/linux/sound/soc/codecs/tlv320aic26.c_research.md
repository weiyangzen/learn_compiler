# Research: sources/linux/sound/soc/codecs/tlv320aic26.c

## Purpose
This file implements an ALSA SoC SPI codec driver for the TI TLV320AIC26. It provides playback/capture DAI support, PLL and audio interface programming, basic mixer controls, simple DAPM routes, and a debug sysfs keyclick trigger.

## Important APIs/Data Structures
- `struct aic26` stores SPI device, regmap, component pointer, clock-provider flag, data format, MCLK, and keyclick settings.
- `aic26_hw_params()` maps sample rates to fsref/divisors, maps word length to AIC26 fields, computes PLL J/D values from MCLK, and programs PLL/audio control registers.
- `aic26_dai_ops` provides `.hw_params`, `.mute_stream`, `.set_sysclk`, and `.set_fmt`.
- `aic26_snd_controls` exposes playback/capture volumes and switches, keyclick controls, and capture source enum.
- DAPM widgets/routes are minimal: `MICIN` and `AUX` to capture, playback to `HPL`/`HPR`.
- `aic26_regmap` uses 16-bit register addresses and values over SPI.

## Control Flow
SPI probe allocates state, initializes SPI regmap, records the SPI pointer, defaults to clock-provider mode, and registers the component/DAI. Component probe resets the codec, powers it up, sets Audio Control 3 to master mode by default, and creates the keyclick sysfs file. DAI setup records MCLK and data format first, then `hw_params()` computes and writes PLL/audio clock settings for the selected stream parameters. Mute updates DAC gain mute bits.

## Dependencies
The driver depends on Linux SPI, regmap, sysfs/device APIs, ASoC DAI/control/DAPM APIs, and `tlv320aic26.h` for page-addressed register constants and enums.

## Integration Points
The SPI driver name is `tlv320aic26-codec`; the DAI is `tlv320aic26-hifi` with stereo playback and capture. Machine drivers must call `set_sysclk()` with a 2 MHz to 50 MHz MCLK before useful `hw_params()` programming. Userspace can inspect/trigger keyclick through the created device attribute.

## Risks
- In `aic26_hw_params()`, `reg` may be used without initialization before conditional `if (aic26->clock_provider)` / `if (fsref == 48000)` assignments; this is a potential bug for non-provider 44.1 kHz modes.
- The mute function writes `0x8080` but masks only `0x8000`, so right/low-byte intent may not take effect.
- The sysfs keyclick attribute is created but there is no explicit remove callback in this file.
- PLL math uses integer division and assumes `mclk / 2048` is suitable.

## Test/Build Signals
Build with SPI, regmap, sysfs, and ASoC. Runtime validation should cover supported sample rates, MCLK boundary rejection, I2S/DSP/right/left-justified formats, playback/capture mute and volume controls, keyclick sysfs show/store, and DAPM routing from inputs/outputs.
