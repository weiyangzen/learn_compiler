# Research: sources/linux/sound/soc/amd/raven/acp3x-pcm-dma.c

## Purpose

`acp3x-pcm-dma.c` implements the Raven ACP3x PCM DMA component for I2S and Bluetooth TDM playback/capture. It allocates PCM buffers, programs ACP page tables/FIFO/ring windows, handles period interrupts, reports positions, and restores stream DMA state after resume.

## Important APIs/Data Structures

- `DRV_NAME` is `acp3x_rv_i2s_dma`.
- `acp3x_pcm_hardware_playback` and `acp3x_pcm_hardware_capture` define supported formats, rates, channels, and period limits.
- `i2s_irq_handler()` clears threshold bits and calls `snd_pcm_period_elapsed()` for SP/BT playback/capture streams.
- `config_acp3x_dma()` writes SRAM PTEs, ring buffer addresses, FIFO addresses/sizes, DMA sizes, and interrupt masks.
- Component callbacks implement `open`, `close`, `hw_params`, `pointer`, and `pcm_new`.

## Control Flow

Probe obtains IRQ flags from platform data, maps the ACP resource, registers the PCM component, requests the shared IRQ, and enables runtime PM. Open allocates `struct i2s_stream_instance`, applies playback or capture constraints, and stores ACP base in private runtime data. `hw_params` uses card `acp3x_platform_info` to assign SP or BT instance, records the substream pointer in `i2s_dev_data`, computes page count, and programs DMA. The IRQ handler services the threshold bit that corresponds to each stored substream. Resume rebuilds DMA for active streams, restores sample resolution, reapplies TDM format when active, and re-enables external interrupts.

## Dependencies

The file depends on `acp3x.h` for ACP register offsets, stream structures, MMIO helpers, constants, and byte-counter helper. It also depends on ALSA SoC PCM/component APIs, platform resources, IRQ handling, and runtime PM.

## Integration Points

`pci-acp3x.c` creates the DMA platform device with memory and IRQ resources plus IRQ flags. `acp3x-i2s.c` consumes the same stream private data for DAI `hw_params` and trigger programming, while card driver data chooses SP versus BT.

## Risks

The driver tracks four possible stream pointers; stale pointer cleanup would cause false period elapsed calls. `acp3x_dma_close()` clears stream pointers but does not free `runtime->private_data`, unlike newer variants. DMA setup assumes page-sized PTE programming from the runtime DMA address and fixed ACP memory windows.

## Test/Build Signals

Build signals include platform alias `acp3x_rv_i2s_dma` and component callbacks resolving against ALSA SoC. Runtime signals are successful IRQ request, valid PCM open/hw_params on SP or BT paths, threshold interrupts producing period elapsed events, pointer movement from ACP linear counters, and resume restoring active streams.
