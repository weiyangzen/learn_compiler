# Research: sources/linux/sound/soc/amd/ps/ps-sdw-dma.c

## Purpose

`ps-sdw-dma.c` implements the common ACP6.3/ACP7.x SoundWire DMA PCM component. It maps SoundWire manager stream IDs to ACP DMA register sets, programs PTEs/ring buffers/watermarks, enables per-stream DMA, reports PCM pointers, and restores DMA configuration after resume.

## Important APIs/Data Structures

- `DRV_NAME` is `amd_ps_sdw_dma`.
- `struct sdw_dma_ring_buf_reg` arrays describe ACP6.3 and ACP7.x SDW0/SDW1 register layouts.
- Enable-register arrays map stream IDs to SDW DMA enable/status registers.
- `acp63_sdw_hardware_playback` and `acp63_sdw_hardware_capture` define 48 kHz stereo playback/capture formats and buffer constraints.
- `struct acp_sdw_dma_stream` holds stream ID, manager instance, DMA address/page count, and byte-count baseline.
- Component callbacks include `open`, `close`, `hw_params`, `trigger`, `pointer`, and `pcm_new`.

## Control Flow

Open obtains the CPU DAI, reads its SoundWire manager instance, allocates stream-private data, and applies PCM constraints. `hw_params` stores the live substream in the correct ACP6.3 or ACP7.x stream array, computes the watermark register and IRQ mask, writes PTEs, configures the SoundWire ring buffer/FIFO window, enables the per-stream interrupt bit, and writes the period watermark. Trigger start/stop writes the stream-specific DMA enable register and polls its status register. Pointer reads the configured linear position counter and wraps it by buffer size. Resume walks all possible active streams, rebuilds PTE/ring/watermark state, and re-enables SDW DMA interrupts.

## Dependencies

The file depends on ALSA SoC/PCM APIs, SoundWire AMD manager data, platform resources, runtime PM, and `acp63.h` for revision constants, register definitions, stream limits, and `struct sdw_dma_dev_data`.

## Integration Points

`pci-ps.c` creates the `amd_ps_sdw_dma` device after SoundWire controller probing and dispatches threshold interrupts into arrays consumed by `ps-common.c` threaded IRQ handlers. The SoundWire CPU DAIs provide `cpu_dai->id` and manager instance information used as DMA stream selectors.

## Risks

ACP6.3 SDW1 supports fewer streams than ACP7.x SDW1, so stream ID bounds depend on the revision-specific arrays. IRQ masks are split across `ACP_EXTERNAL_INTR_CNTL` and `CNTL1`, making mismatches hard to diagnose. Resume restoration assumes `runtime->private_data` is intact for every stored substream. The component registers no DAI of its own, so it depends entirely on external SoundWire CPU DAI topology.

## Test/Build Signals

Build signals include platform alias `amd_ps_sdw_dma` and references to SoundWire AMD types. Runtime signals are valid playback/capture open at 48 kHz, successful DMA enable status polling, parent IRQs producing `snd_pcm_period_elapsed()`, pointer advancement from linear counters, and resume restoring active SDW streams without invalid DMA channel errors.
