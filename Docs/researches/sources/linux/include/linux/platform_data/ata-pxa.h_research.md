# Research: sources/linux/include/linux/platform_data/ata-pxa.h

## Purpose
Defines platform data for the generic PXA PATA driver.

## Important APIs/Data Structures
`struct pata_pxa_pdata` contains `dma_dreq`, `reg_shift`, and `irq_flags`.

## Control Flow
Board code supplies DMA request line, register spacing shift, and IRQ flags. The PATA driver uses these during resource setup and interrupt registration.

## Dependencies
No includes are present; uses `uint32_t` from the including context.

## Integration Points
Connects PXA board files to the ATA/PATA driver, DMA request routing, and IRQ configuration.

## Risks
Wrong `reg_shift` changes register addressing. Incorrect `dma_dreq` or `irq_flags` can break DMA operation or interrupt delivery.

## Test/Build Signals
Build PXA PATA support and run storage probe, PIO/DMA transfer, and interrupt handling tests on target hardware.
