# Research: sources/linux/sound/soc/uniphier/aio-dma.c

## Purpose

`aio-dma.c` registers the UniPhier AIO DMA-side ASoC component and implements PCM/compressed stream movement over the AIO ring-buffer DMA hardware. It is the runtime bridge between ALSA period accounting and the low-level AIO DMA channel/ring-buffer helpers declared in `aio.h`.

## Important APIs/Data Structures

- `uniphier_aiodma_hw` defines PCM capabilities: mmap/interleaved access, 256-byte buffer alignment, 256-4096 byte periods, up to 1024 periods, and a 128 KiB buffer.
- `uniphier_soc_platform` provides component callbacks: `.open`, `.prepare`, `.trigger`, `.pointer`, `.mmap`, `.pcm_new`, and `.compress_ops`.
- `aiodma_irq()` walks every `struct uniphier_aio` and both `struct uniphier_aio_sub` directions looking for active ring-buffer IRQs.
- `uniphier_aiodma_soc_register_platform()` maps AIO registers, creates the regmap, requests the IRQ, and registers the component.

## Control Flow

Open installs the fixed hardware constraints and requires buffer bytes to step by 256. Prepare programs the DMA channel, then sets the ring-buffer start/end and the initial period threshold under `sub->lock`.

On start, trigger synchronizes ring-buffer offsets, enables the DMA channel, and marks `sub->running`. On stop it clears `running` before disabling the channel. Pointer synchronizes hardware/software ring-buffer state and reports either `rd_offs` for output or `wr_offs` for input.

The IRQ handler scans all AIO substreams because the interrupt is shared at the platform device. For PCM, `aiodma_pcm_irq()` advances the threshold by one ALSA period, synchronizes ring-buffer counters, clears the hardware interrupt, then calls `snd_pcm_period_elapsed()`. For compressed streams, `aiodma_compr_irq()` performs the same sequence using fragment size and `snd_compr_fragment_elapsed()`.

## Dependencies

This file depends on ALSA SoC component APIs, ALSA PCM/compress callbacks, Linux DMA mask and mmap helpers, regmap-mmio, platform IRQ/resource APIs, and UniPhier helpers from `aio.h` such as `aiodma_ch_set_param()`, `aiodma_rb_set_buffer()`, and `aiodma_rb_sync()`.

## Integration Points

`uniphier_aio_probe()` in the shared UniPhier driver calls `uniphier_aiodma_soc_register_platform()` to install this component. CPU DAIs retrieve their owning `struct uniphier_aio` with `uniphier_priv()`, while this file uses the same `aio->sub[stream]` state to connect ALSA substreams to hardware DMA maps. The component also exports UniPhier compressed-audio support through `uniphier_aio_compress_ops`.

## Risks

Period size is manually converted to bytes in several paths; any mismatch with runtime format/channel assumptions can desynchronize thresholds. The IRQ handler relies on `sub->running` and `aiodma_rb_is_irq()` to filter shared interrupts, so stale stream pointers could misroute period notifications. `mmap()` directly remaps the runtime DMA address with write-combine attributes, which depends on managed buffer allocation and the 33-bit DMA mask being correct.

## Test/Build Signals

Build coverage comes from the UniPhier AIO objects that reference `uniphier_aiodma_soc_register_platform()`. Runtime signals include successful platform resource ioremap, regmap creation, IRQ request, `dma_set_mask_and_coherent(DMA_BIT_MASK(33))`, ALSA PCM open/prepare/start/stop, mmap playback/capture, and period/fragment elapsed callbacks under real DMA interrupts.
