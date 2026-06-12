# Research: sources/linux/sound/soc/codecs/pcm179x.c

## Purpose
This file implements the bus-independent ASoC codec logic for TI PCM179x/PCM1792A DACs. It defines regmap access policy, playback DAI operations, mute and volume controls, DAPM outputs, and a common initialization API for I2C and SPI wrappers.

## Important APIs/Data Structures
`struct pcm179x_private` stores the regmap, selected DAI format, and current rate. Exported items are `pcm179x_regmap_config` and `pcm179x_common_init()`. Key static objects are `pcm179x_dai_ops`, `pcm179x_controls`, `pcm179x_dapm_widgets`, `pcm179x_dapm_routes`, `pcm179x_dai`, and `soc_component_dev_pcm179x`.

## Control Flow
Bus wrappers call `pcm179x_common_init()` after creating a regmap. Common init allocates private data, stores regmap in driver data, and registers the ASoC component and DAI. `set_dai_fmt()` stores the requested format. `hw_params()` validates right-justified or I2S format and 16/24/32-bit widths, then writes the format field and enables ATLD in `PCM179X_FMT_CONTROL`. `mute_stream()` updates the soft-mute bit. Controls expose DAC volume, invert output, and rolloff filter switches.

## Dependencies
The common driver depends on ALSA SoC, PCM params, TLV controls, regmap, device-managed allocation, and `pcm179x.h` for exported format masks and prototypes. Regmap transport comes from bus-specific wrappers.

## Integration Points
`pcm179x-i2c.c` and `pcm179x-spi.c` use the exported regmap config and common init. Machine drivers use DAI `pcm179x-hifi`, stereo playback, continuous 10 kHz to 200 kHz rates, and the formats declared by `PCM1792A_FORMATS`.

## Risks
Format validation is deferred until `hw_params()`. Left-justified and DSP modes are unsupported. Register callbacks make status registers 0x16 and 0x17 readable but not writeable; adding controls for those registers would fail. There is no common exit hook because current state is devm-managed and synchronous.

## Test/Build Signals
Build linkage is signaled by `EXPORT_SYMBOL_GPL(pcm179x_regmap_config)` and `EXPORT_SYMBOL_GPL(pcm179x_common_init)`. Runtime signals include invalid format logs, `-EINVAL` for unsupported widths, and regmap update errors.
