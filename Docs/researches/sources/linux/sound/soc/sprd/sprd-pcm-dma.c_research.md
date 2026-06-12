# Research: sources/linux/sound/soc/sprd/sprd-pcm-dma.c

## Purpose
`sprd-pcm-dma.c` registers the Spreadtrum ALSA SoC PCM platform component. It supplies PCM DMA operations for normal playback/capture and attaches the compressed-offload operations implemented in `sprd-pcm-compress.c`.

## Important APIs/Data Structures
- `struct sprd_pcm_dma_private` is per-substream state with DMA parameters, two channel slots, hardware-channel count, and buffer address offset.
- `struct sprd_pcm_dma_data` tracks a DMA channel, descriptor, cookie, DMA link-list memory, and previous pointer.
- `sprd_pcm_hardware` defines interleaved mmap-capable S16/S24 playback/capture constraints with Spreadtrum-specific period and buffer limits.
- The `sprd_soc_component` provides `.open`, `.close`, `.hw_params`, `.hw_free`, `.trigger`, `.pointer`, `.pcm_new`, and `.compress_ops`.

## Control Flow
Open installs hardware constraints, allocates private state, and allocates a coherent DMA link-list buffer for each possible hardware channel. `hw_params` fetches DAI DMA parameters, lazily requests named DMA channels, splits the ALSA ring buffer across mono/stereo hardware channels, configures DMA slave addresses and widths, builds a scatterlist per channel, and prepares a Spreadtrum DMA link-list descriptor. Trigger start submits descriptors and issues pending DMA; pause/resume call DMAengine pause/resume; stop terminates channels. Pointer queries each active DMA channel and combines per-channel residues into one ALSA frame position. Probe initializes optional reserved memory and registers the component for `sprd,pcm-platform`.

## Dependencies
This file depends on ALSA SoC component APIs, PCM params, DMAengine, Spreadtrum DMA flags/link-list support, reserved-memory attachment, and `sprd-pcm-dma.h`. The component expects CPU DAIs to provide `struct sprd_pcm_dma_params` via `snd_soc_dai_get_dma_data()`.

## Integration Points
CPU DAIs hand over DMA endpoint names, physical FIFO addresses, fragment lengths, and bus widths through `sprd_pcm_dma_params`. The PCM platform provides the common audio DMA component for machine links and embeds `sprd_platform_compress_ops` for compressed streams. Device tree binds the component with `compatible = "sprd,pcm-platform"`.

## Risks
Pointer calculation depends on DMAengine residue/address semantics and may be sensitive to multi-channel wraparound. DMA channels are requested lazily but released on errors and `hw_free`, so repeated parameter changes need testing. If a CPU DAI supplies no DMA params, `hw_params` returns success and leaves no DMA descriptor, making the platform inert for that stream. Period and buffer constraints are fixed to `SPRD_PCM_DMA_BRUST_LEN` steps.

## Test/Build Signals
Compile with the Spreadtrum ASoC platform enabled and verify the exported compress symbol links. Runtime signals include successful reserved-memory setup or a warning fallback, fixed PCM buffer allocation, valid DMA channel requests by name, period callbacks when `runtime->no_period_wakeup` is false, clean trigger pause/resume/stop paths, and accurate `aplay`/`arecord` pointer progression.
