# Research: sources/linux/sound/soc/amd/yc/acp6x-pdm-dma.c

## Purpose
This file implements the AMD Yellow Carp ACP6x PDM DMA platform component and CPU DAI for digital microphone capture. It configures ACP WOV/PDM registers, maps ALSA PCM buffers through the ACP ATU scratch page table, tracks DMA position, and handles suspend/resume restoration.

## Important APIs and Data Structures
Important definitions include `acp6x_pdm_hardware_capture`, `pdm_gain`, `acp6x_pdm_component`, and `acp6x_pdm_dai_driver`. Runtime state is split between `pdm_dev_data` from `acp6x.h` and per-stream `pdm_stream_instance`. Key callbacks are `.open`, `.close`, `.hw_params`, `.pointer`, `.pcm_new`, and DAI `.trigger`.

## Control Flow
Probe maps the ACP MMIO resource and registers one capture DAI. PCM open allocates private stream state, applies fixed 48 kHz stereo S32_LE constraints, and enables PDM interrupts. `hw_params` builds ATU page entries and programs ring buffer address, size, and watermark. Trigger start sets channel and decimation registers, samples the linear byte counter, and starts PDM DMA; stop disables DMA and flushes the FIFO. PM resume rebuilds DMA configuration for an active capture stream.

## Dependencies
It depends on the ACP register offsets and accessors in `acp6x.h`, Linux platform and MMIO APIs, ASoC component/DAI APIs, ALSA PCM managed buffers, runtime PM, bitfield helpers, and the parent PCI interrupt handler for period notifications.

## Integration Points
The driver binds to `acp_yc_pdm_dma` created by `pci-acp6x.c`. It is referenced by `acp6x-mach.c` as both CPU DAI and platform component. Its `capture_stream` pointer is consumed by the PCI IRQ handler to call `snd_pcm_period_elapsed()`.

## Risks
The source declares `size_t size, period_bytes;` twice in `acp6x_pdm_dma_hw_params()`, which is a compile-time risk in this snapshot. Capture is hard-coded to two channels at 48 kHz, and timeout polling around DMA enable/disable is sensitive to hardware state. The `direction` parameters are unused, so adding playback-like paths would need careful refactoring.

## Test and Build Signals
Build signals include clean compilation of the component and no duplicate declaration errors. Runtime signals are successful component registration, valid managed DMA buffer allocation, period interrupts during capture, monotonic PCM pointer updates, and suspend/resume continuing capture without stale ATU entries.
