# Research: sources/linux/sound/soc/loongson/loongson_dma.c

## Purpose

This file implements the custom PCM/DMA component used by the Loongson PCI I2S controller, building cyclic descriptor chains and controlling the hardware DMA order registers.

## Important APIs and Data Structures

- `struct loongson_dma_desc` mirrors the hardware DMA descriptor layout, including low/high address fields.
- `struct loongson_runtime_data` stores descriptor arrays, a saved position descriptor, and stream DMA metadata.
- `ls_pcm_hardware` defines PCM constraints, formats, period limits, and buffer size.
- `loongson_i2s_component` exports ASoC component callbacks.

## Control Flow

Open applies 128-byte alignment constraints, allocates coherent descriptor storage, retrieves stream DMA data from the CPU DAI, and stores runtime private data. `hw_params` validates period divisibility, creates a circular descriptor ring over the PCM buffer, and initializes the position descriptor. Trigger start writes the descriptor address plus control bits to the order register; stop saves the current descriptor and sets the stop bit. Pointer requests ask hardware to write current descriptor state and convert source address delta to frames. IRQ simply reports period elapsed.

## Dependencies

The component depends on Loongson I2S DMA data from `loongson_i2s_pci.c`, coherent DMA allocation, 64-bit MMIO accessors, ASoC component APIs, and fixed-buffer PCM allocation.

## Integration Points

The PCI I2S probe registers this component with `loongson_i2s_dai`, providing DMA order registers and IRQs via `struct loongson_dma_data`.

## Risks

Busy-waiting on order bits can stall if hardware does not respond. Descriptor lengths are in words (`period_len >> 2`), so unsupported non-word period sizes would be unsafe; open constrains to 128-byte multiples. Pointer math assumes playback/capture descriptors use `saddr` relative to runtime DMA base.

## Test and Build Signals

Runtime signals include successful IRQ requests for TX/RX DMA, period interrupts, stable pointer movement, and no invalid trigger or descriptor-size errors.
