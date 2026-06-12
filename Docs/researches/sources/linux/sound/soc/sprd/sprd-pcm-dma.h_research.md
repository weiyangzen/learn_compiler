# Research: sources/linux/sound/soc/sprd/sprd-pcm-dma.h

## Purpose
`sprd-pcm-dma.h` is the shared Spreadtrum PCM/compress contract. It defines PCM DMA endpoint parameters, compressed playback telemetry, compressed DSP operation callbacks, and the exported compressed-operation table consumed by the PCM platform component.

## Important APIs/Data Structures
- `SPRD_PCM_CHANNEL_MAX` fixes the hardware split to two DMA channels.
- `struct sprd_pcm_dma_params` carries per-channel FIFO physical address, DMA data width, DMA fragment length, and DMA request name.
- `struct sprd_compr_playinfo` is the DSP-updated play-info area shared with compressed playback.
- `struct sprd_compr_params` packages stream direction, rate, codec format, channel count, period data, and physical play-info location for DSP setup.
- `struct sprd_compr_callback`, `struct sprd_compr_ops`, and `struct sprd_compr_data` define the interface between the ALSA compress layer and lower DSP/DAI glue.

## Control Flow
Normal PCM code reads `sprd_pcm_dma_params` during `hw_params` to configure DMAengine channels. Compressed open obtains `sprd_compr_data` from the CPU DAI, registers a drain callback, then uses `sprd_compr_ops` throughout set-params, trigger, drain, and close. The DSP writes `sprd_compr_playinfo` into the shared info buffer, which the compressed pointer operation exposes to ALSA.

## Dependencies
The header depends on ALSA compressed operations (`struct snd_compress_ops`), kernel DMA address types, and the Spreadtrum platform implementations in `sprd-pcm-dma.c` and `sprd-pcm-compress.c`.

## Integration Points
CPU DAI or DSP-facing drivers are expected to fill `sprd_compr_data` and `sprd_pcm_dma_params` and attach them to DAI data. The PCM component imports `sprd_platform_compress_ops` from the compress implementation.

## Risks
The header makes assumptions about two-channel hardware and 32-bit physical fields in `sprd_compr_params` (`info_phys` is `u32`), so large-address systems require validation. The DSP operation table has no optional-operation guards in the caller; providers must supply a complete, valid table. `period` and `periods` fields exist in `sprd_compr_params` but the current compress code does not fully populate them, so external DSP code must not assume they are meaningful unless audited.

## Test/Build Signals
Build should verify `sprd_platform_compress_ops` resolves exactly once and all users include the header with compatible ALSA declarations. Runtime validation should inspect CPU DAI DMA params, DSP callback registration, and correct updates to `sprd_compr_playinfo.current_data_offset`.
