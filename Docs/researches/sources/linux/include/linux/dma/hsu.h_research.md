# Research: sources/linux/include/linux/dma/hsu.h

## Purpose
This header defines platform glue for Intel HSU DMA controllers.

## Important APIs/Data Structures
`struct hsu_dma_chip` stores device, register base, IRQ, channel count, DMA mask, private pointer, and optional platform data. APIs include `hsu_dma_get_status()`, `hsu_dma_do_irq()`, `hsu_dma_probe()`, and `hsu_dma_remove()`, with stubs when HSU DMA support is disabled.

## Control Flow
Glue code fills chip data, calls probe, routes interrupt status through `hsu_dma_do_irq()`, optionally queries per-channel status, and calls remove during teardown.

## Dependencies
It depends on device objects, MMIO, IRQ handling, DMA masks, and HSU DMA platform data.

## Integration Points
This is the interface between bus/platform discovery code and the HSU DMA engine implementation.

## Risks
Invalid channel numbers or status values can confuse interrupt dispatch. Probe data must match hardware register layout and DMA addressing capability.

## Test/Build Signals
Signals include enabled/disabled Kconfig builds, probe/remove, IRQ status dispatch per channel, and DMA transfers on each exposed channel.
