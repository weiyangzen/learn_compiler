# Research: sources/linux/sound/soc/au1x/i2sc.c

## Purpose
This file implements the older Au1000/Au1500/Au1100 I2S controller DAI. It configures I2S/justified format, sample width, controller enablement, and legacy DMA handoff for stereo playback and capture.

## Important APIs and Data Structures
- `struct au1xpsc_audio_data` from `psc.h` stores MMIO, config bits, DMA IDs, and PM state.
- `au1xi2s_dai_driver` exposes symmetric stereo playback/capture with continuous rates and many 8/16/18/20/24-bit formats.
- `au1xi2s_dai_ops` implements startup, trigger, hw_params, and set_fmt.
- `msbits_to_reg()` maps ALSA meaningful sample bits to hardware size fields.

## Control Flow
Probe allocates context, maps MMIO, reads playback/capture DMA resources, stores drvdata, and registers the component/DAI. `set_fmt()` validates I2S/MSB/LSB modes, clock inversion, and requires the CPU DAI to be bit/frame provider. `hw_params()` stores the sample width bits in the cached config. Startup passes DMA IDs to the PCM component. Trigger start enables the controller clock, enables TX or RX FIFO, and writes config; trigger stop clears the FIFO enable and powers the controller off. Remove and suspend disable the controller.

## Dependencies
The file depends on Au1x hardware headers, raw MMIO access, ASoC DAI APIs, platform DMA resources, and the legacy `alchemy-pcm-dma` platform component.

## Integration Points
The platform driver name is `alchemy-i2sc`. Machine drivers must bind this CPU DAI to a codec and to the legacy DMA component. The note in the file states the supplied I2S controller clock must be 256 times the sample rate.

## Risks
The driver does not program sample-rate clocks itself, so board clock setup must be correct. It powers off the whole controller when stopping one stream, which can affect duplex use if not coordinated. Format naming maps ASoC MSB/LSB to hardware right/left-justified bits in a hardware-specific way. Raw MMIO access and cached config can diverge if registers are changed externally.

## Test and Build Signals
Build with `SND_SOC_AU1XI2SC` should compile this driver. Runtime checks should verify supported DAI formats, stereo playback/capture, sample-width rejection for unsupported widths, DMA handoff, and suspend/remove disabling the controller.
