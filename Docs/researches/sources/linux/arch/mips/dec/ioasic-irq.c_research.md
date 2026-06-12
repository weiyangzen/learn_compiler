# Research: sources/linux/arch/mips/dec/ioasic-irq.c

## Purpose
- Configures Linux IRQ descriptors for DEC IOASIC interrupt lines and distinguishes ordinary level interrupts from informational and error DMA events.

## Important APIs and Data Structures
- `init_ioasic_irqs(int base)` is the exported initializer.
- `ioasic_irq_type` handles regular level-triggered IOASIC lines; `ioasic_dma_irq_type` handles DMA-specific lines with explicit clear-on-ack/eoi behavior.
- `IO_IRQ_DMA_INFO` marks which DMA interrupts are informational and should use edge handling.

## Control Flow
- Initialization masks all IOASIC interrupts, then assigns chip/handler pairs across the IRQ range starting at `base`.
- Non-DMA lines use `handle_level_irq`.
- DMA lines use `handle_edge_irq` for informational sources and `handle_fasteoi_irq` for error sources that must stay asserted until corrective action is complete.

## Dependencies
- Depends on IOASIC register accessors and interrupt-number constants from DEC headers.

## Integration Points
- Called by DEC machine setup for KN02-BA, KN02-CA, and KN03-style systems.

## Risks
- Correct behavior depends on classifying DMA sources accurately; a wrong handler style can lose retriggers or clear an error too early.

## Test/Build Signals
- Signals include successful masking/unmasking of IOASIC bits and correct behavior of informational versus error DMA interrupt handlers.
