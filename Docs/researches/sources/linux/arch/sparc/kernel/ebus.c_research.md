# Research: sources/linux/arch/sparc/kernel/ebus.c

## Purpose
Supplies the reusable EBus DMA helper library for SPARC systems. It manages controller reset, IRQ hookup, descriptor/address programming, and DMA enable state around the EBDMA register block.

## Important APIs/Data Structures
- `struct ebus_dma_info` is the caller-owned descriptor; this file fills behavior around its `regs`, `irq`, `flags`, `name`, `callback`, and lock.
- Register offsets/constants such as `EBDMA_CSR`, `EBDMA_ADDR`, `EBDMA_COUNT`, and the `EBDMA_CSR_*` bit definitions define the controller interface.
- Exported APIs: `ebus_dma_register()`, `ebus_dma_irq_enable()`, `ebus_dma_unregister()`, `ebus_dma_request()`, `ebus_dma_prepare()`, `ebus_dma_residue()`, `ebus_dma_addr()`, and `ebus_dma_enable()`.

## Control Flow
- `ebus_dma_register()` validates the descriptor, resets the engine, and programs a baseline CSR.
- `ebus_dma_irq_enable()` optionally requests the shared IRQ, then toggles interrupt enable in CSR under the per-engine spinlock.
- `ebus_dma_irq()` acknowledges CSR status and reports either error, DMA-complete, or device-complete events through the client callback.
- `ebus_dma_prepare()` resets the engine, selects transfer direction, enables counting/next-address behavior, and leaves the controller ready for requests.
- `ebus_dma_request()` validates length and loads count/address only if DMA is enabled and next-address is free.

## Dependencies
- Uses Linux IRQ APIs, delays, and MMIO helpers `readl()/writel()`.
- Depends on the public EBus DMA contract in `<asm/ebus_dma.h>`.

## Integration Points
- Designed as a helper for EBus device drivers rather than a standalone platform driver.
- Client callbacks receive `EBUS_DMA_EVENT_*` notifications and must interpret completion/error semantics.

## Risks
- The API assumes callers serialize lifecycle correctly; enabling interrupts twice or mismanaging `flags` can leak IRQ state.
- Reset polling uses fixed microsecond loops and may hide slower hardware behavior.
- `ebus_dma_request()` only supports lengths below `1 << 24`.

## Test/Build Signals
- Exported symbols are a build signal for downstream EBus drivers.
- Runtime signals include `DMA error!` critical logs, callback delivery, and residue/address reads matching programmed transfers.
