# Research: sources/linux/sound/arm/pxa2xx-pcm-lib.c

## Purpose
`pxa2xx-pcm-lib.c` provides exported ALSA/ASoC PCM helper routines for PXA2xx-style DMAengine audio streams. It centralizes hardware constraints, DMA slave configuration, trigger/pointer handling, channel open/close, and buffer preallocation.

## Important APIs/Data Structures
- `pxa2xx_pcm_hardware` defines supported formats, mmap/interleaved/pause/resume flags, period/buffer limits, and FIFO size.
- Exported PCM callbacks include `pxa2xx_pcm_open()`, `close()`, `hw_params()`, `prepare()`, `trigger()`, and `pointer()`.
- `pxa2xx_pcm_preallocate_dma_buffer()` allocates a fixed write-combined DMA buffer for all PCM streams.
- ASoC wrappers `pxa2xx_soc_pcm_*()` adapt the same helpers to `snd_soc_component` callback signatures.
- `pxa2xx_soc_pcm_new()` coerces a 32-bit DMA mask and preallocates PCM buffers.

## Control Flow
Open installs the static hardware profile, obtains DAI DMA data from the CPU DAI, adds 32-byte step constraints for period and buffer sizes, requires an integer period count, and requests a DMA slave channel by name. Hardware params convert ALSA parameters to a DMA slave config, fill it from DAI DMA data, and apply it with `dmaengine_slave_config()`. Trigger and pointer delegate to generic DMAengine PCM helpers. Close releases the DMA channel. Prepare is currently a no-op.

## Dependencies
- ALSA core and PCM params.
- ASoC runtime/DAI DMA data helpers.
- DMAengine PCM helpers and PXA DMA channel naming.
- Kconfig selection of `SND_DMAENGINE_PCM`.

## Integration Points
- Exported symbols are used by PXA ASoC platform/component drivers.
- Kbuild always includes this file in `snd-pxa2xx-lib` when `SND_PXA2XX_LIB` is enabled.
- DAI drivers must provide `snd_dmaengine_dai_dma_data` with valid channel names and slave addresses.

## Risks
- If no DMA params are attached, open and hw_params return success without configuring DMA, so callers must ensure that path is intended.
- Period and buffer sizes must be multiples of 32 to avoid documented playback sample loss.
- The helper assumes a 32-bit coherent DMA mask is sufficient and required.

## Test/Build Signals
- Build requires DMAengine PCM and ASoC headers/users.
- Runtime validation should show DMA channel allocation by DAI channel name and successful `dmaengine_slave_config()`.
- PCM hw_params tests should reject period or buffer sizes violating the 32-byte constraints.
