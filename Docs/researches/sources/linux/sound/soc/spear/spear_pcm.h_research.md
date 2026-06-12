# Research: sources/linux/sound/soc/spear/spear_pcm.h

## Purpose
This header declares the shared SPEAr PCM DMAengine registration helper.

## Important APIs/Data Structures
The sole API is `devm_spear_pcm_platform_register(struct device *dev, struct snd_dmaengine_pcm_config *config, bool (*filter)(struct dma_chan *chan, void *slave))`.

## Control Flow
No executable flow exists in the header. Callers pass a device, mutable PCM config, and DMA filter; `spear_pcm.c` fills and registers the PCM platform.

## Dependencies
It depends on `struct snd_dmaengine_pcm_config`, `struct device`, `struct dma_chan`, and boolean types from the surrounding kernel headers.

## Integration Points
SPEAr SPDIF input/output drivers include this header to register their PCM backend.

## Risks
Callers must provide a valid config storage object because the helper writes through it. The filter pointer must match the platform DMA data type supplied by the SPDIF drivers.

## Test/Build Signals
Compile signal is successful use by SPEAr SPDIF drivers. Runtime signal is DMAengine PCM registration and channel acquisition.
