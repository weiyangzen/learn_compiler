# Research: sources/linux/sound/soc/kirkwood/kirkwood-dma.c

## Purpose

This file implements the PCM/DMA component for the Kirkwood/MVEBU audio controller, handling buffer allocation, DMA window programming, byte-count interrupts, and PCM pointer reporting.

## Important APIs and Data Structures

- `kirkwood_dma_snd_hw` defines PCM capabilities and constraints.
- `kirkwood_soc_component` exports the ASoC component callbacks.
- `struct kirkwood_dma_data` is shared with the I2S driver and stores MMIO, IRQ, burst size, and active substreams.
- `kirkwood_dma_conf_mbus_windows()` configures MBUS target windows for playback or capture DMA addresses.

## Control Flow

Open applies burst-related constraints, lazily requests the shared IRQ, enables diagnostic error interrupts, and reserves one playback or capture substream. `hw_params` configures MBUS windows when DRAM target information is available. `prepare` writes buffer address, buffer size, and period byte interrupt count. The IRQ handler acknowledges byte interrupts and calls `snd_pcm_period_elapsed()` for active streams. Close clears substream ownership and frees the IRQ when idle.

## Dependencies

It depends on ASoC component APIs, DMA mapping, `mv_mbus_dram_info()`, Kirkwood register definitions, and the I2S driver's registration of `kirkwood_dma_data` as CPU DAI driver data.

## Integration Points

`kirkwood-i2s.c` registers this component with two DAIs. Machine drivers use the resulting PCM devices through the ASoC card links.

## Risks

IRQ sharing and lazy allocation require accurate substream bookkeeping. MBUS window matching is address based and must match DRAM layout. Period and buffer sizes must align with hardware burst constraints or interrupts/pointers drift.

## Test and Build Signals

Runtime signals include successful IRQ request, error interrupt warnings, advancing byte-count pointers, and period interrupts only when `KIRKWOOD_INT_CAUSE_PLAY_BYTES` or `REC_BYTES` are enabled.
