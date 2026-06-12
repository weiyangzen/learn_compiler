# Research: sources/linux/sound/soc/au1x/psc-i2s.c

## Purpose
This file implements the PSC I2S CPU DAI for Au12x0/Au1550-style Alchemy SoCs. It configures PSC I2S mode, supports I2S/justified formats, starts/stops PSC streams, and cooperates with the PSC DBDMA PCM component.

## Important APIs and Data Structures
- `struct au1xpsc_audio_data` stores PSC MMIO, cached I2S config, current rate, copied DAI driver, PM state, and DMA IDs.
- `au1xpsc_i2s_dai_template` advertises playback/capture at 8-192 kHz, S16_LE/S24_LE, and 2-8 channels.
- `au1xpsc_i2s_dai_ops` implements set_fmt, hw_params, trigger, and startup.
- Helper macros select TX/RX start, stop, FIFO clear, and busy bits based on stream direction.

## Control Flow
Probe maps PSC MMIO, reads DBDMA resource IDs, preserves the platform-selected PSC clock, switches the PSC to I2S mode, clears I2S config, preconfigures FIFO thresholds, names the DAI after the platform device, and registers the component. `set_fmt()` validates format, inversion, and provider/consumer mode and updates cached config. `hw_params()` rejects incompatible reconfiguration while TX/RX are busy, otherwise stores bit depth and rate. Trigger start configures the PSC lazily if both streams are idle, clears FIFO, starts the requested direction, and waits for busy confirmation. Trigger stop stops the direction and suspends PSC if both streams are idle.

## Dependencies
The file depends on Au1xxx PSC register definitions, raw MMIO, ASoC DAI APIs, platform DMA resources, PM helpers, and the `au1xpsc-pcm` DBDMA component.

## Integration Points
The platform driver name is `au1xpsc_i2s`. Machine drivers use instance-specific names such as `au1xpsc_i2s.1`, `au1xpsc_i2s.2`, or `au1xpsc_i2s.3`, paired with matching `au1xpsc-pcm` instances and codecs such as WM8731.

## Risks
A file comment says only PSC slave mode is supported so far, but `set_fmt()` contains both provider and consumer cases; board behavior depends on actual clocks. Configuration is delayed until trigger because codec clocks may be off earlier, which makes trigger failures possible. Busy-wait timeouts guard PSC readiness and stream start. Active duplex streams cannot change rate or bit depth independently.

## Test and Build Signals
Build with `SND_SOC_AU1XPSC_I2S`. Runtime checks should cover DB1200/DB1300/DB1550 I2S variants, codec-clock-dependent trigger start, stop/suspend cleanup, DBDMA operation, and rejection of mismatched duplex parameters.
