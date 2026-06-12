# Research: sources/linux/sound/soc/meson/aiu-encoder-i2s.c

## Purpose
This file implements the AIU I2S encoder DAI operations. It programs I2S source descriptors, data format, bit/sample clock ratios, LRCLK/BCLK polarity and skew, and master-clock rate handling for Meson AIU playback into I2S/HDMI-style sinks.

## Important APIs and Data Structures
The exported DAI ops object is `aiu_encoder_i2s_dai_ops`. Important functions include `aiu_encoder_i2s_hw_params()`, `aiu_encoder_i2s_hw_free()`, `aiu_encoder_i2s_set_fmt()`, `aiu_encoder_i2s_set_sysclk()`, `aiu_encoder_i2s_startup()`, `aiu_encoder_i2s_shutdown()`, `aiu_encoder_i2s_setup_desc()`, and the divider helpers for legacy vs `AIU_CLK_CTRL_MORE` platforms.

The file uses `struct aiu` from `aiu.h` for clock handles and platform quirks. It constrains channels to either 2 or 8 with `hw_channel_constraints`.

## Control Flow
Startup constrains channel count to 2 or 8 and bulk-enables the I2S clocks. `set_sysclk` programs the I2S MCLK when the CPU is clock output provider. `set_fmt` accepts CPU-master mode, I2S or left-justified format, computes LRCLK/BCLK inversion behavior, and writes skew and inversion bits.

`hw_params` disables the I2S divider, resets/synchronizes the I2S pipeline, writes descriptor mode for 16-bit or 32-bit physical width and 2/8 channels, derives the oversampling factor from MCLK/sample-rate, requires divisibility by 64, sets LRCLK ratio to 64 BCLKs, programs either legacy divider or `CLK_CTRL_MORE` divider, forces HDMI to use AMCLK, then reenables the divider. `hw_free` disables the divider and shutdown disables the I2S clocks.

## Dependencies
The file depends on common clock APIs, ASoC DAI/PCM parameter helpers, bitfield helpers, `aiu.h`, and AIU register definitions. Divider behavior depends on `aiu_platform_data.has_clk_ctrl_more_i2s_div`.

## Integration Points
`aiu.c` assigns these ops to the `I2S Encoder` CPU DAI. DAPM routes feed `I2S Encoder Playback` from `I2S FIFO Playback`, and codec-control components can consume the encoded stream. Machine drivers configure sysclk and DAI format through standard ASoC calls.

## Risks
Only 2-channel and 8-channel modes are accepted; intermediate channel counts fail. The 16-bit/8-channel path has a hardware-specific 50% divider adjustment and rejects odd divider factors. Clock derivation assumes MCLK is already set to an exact rate compatible with the sample rate. Format support is limited to I2S and left-justified CPU-master operation.

## Test and Build Signals
Build signals include AIU module compilation with exported `aiu_encoder_i2s_dai_ops`. Runtime signals include successful startup clock enable, accepted 2- and 8-channel streams, rejected unsupported widths/channels/formats, correct BCLK/LRCLK polarity on connected codecs, and stable playback after divider disable/reprogram/enable cycles.
