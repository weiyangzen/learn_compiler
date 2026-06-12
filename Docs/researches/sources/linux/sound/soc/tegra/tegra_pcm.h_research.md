# Research: sources/linux/sound/soc/tegra/tegra_pcm.h

## Purpose
This header declares the common Tegra PCM dmaengine helper interface used by Tegra ASoC CPU DAI and component drivers.

## Important APIs/data structures
The header exposes component-style callbacks for PCM creation, open, close, hardware-parameter setup, and pointer reporting. It also exposes platform registration helpers, including a devm variant and a variant that registers with explicit TX/RX DMA channel names. The only included external types come from `sound/dmaengine_pcm.h` and `sound/asound.h`.

## Control flow
There is no executable control flow in the header. Implementations in `tegra_pcm.c` register dmaengine PCM platforms, request channels, configure DMA slave settings, and allocate PCM buffers.

## Dependencies
Consumers need ALSA ASoC component and PCM types, `struct device`, and `struct snd_dmaengine_pcm_config`. The registration helper with channel names requires caller-owned channel-name storage that remains valid for the registered PCM lifetime.

## Integration points
Tegra I2S, SPDIF, AC97, ADMAIF, and other audio drivers can include this file to share a consistent PCM implementation. It bridges CPU DAI DMA metadata to generic dmaengine PCM.

## Risks
The interface assumes dmaengine is the transport. Drivers with hardware-specific FIFO or ADMA behavior must still provide correct DAI DMA data and channel names. Misusing standard versus devm registration can leak or double-unregister PCM state.

## Test/build signals
Compilation validates that all Tegra users agree on callback signatures. Runtime validation comes through successful PCM device creation and stream open/hw_params/pointer callbacks. ABI-sensitive changes should be built with all Tegra ASoC objects enabled.
