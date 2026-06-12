# Research: sources/linux/drivers/scsi/sun3x_esp.c

## Purpose
`sun3x_esp.c` is the ESP SCSI frontend for Sun3x systems. It adapts Sun3x ESP and DMA registers to the generic `esp_scsi` core by providing register accessors, DMA operations, probe/remove handling, and platform-driver registration.

## Important APIs/Data Structures
The key interface is `struct esp_driver_ops sun3x_esp_ops`, which supplies `esp_write8`, `esp_read8`, `irq_pending`, `reset_dma`, `dma_drain`, `dma_invalidate`, `send_dma_cmd`, and `dma_error`. The driver uses `struct esp` from `esp_scsi.h` as host-private state and `scsi_esp_template` as the SCSI host template. DMA register offsets are local constants: `DMA_CSR`, `DMA_ADDR`, `DMA_COUNT`, and `DMA_TEST`.

## Control Flow
Probe allocates a SCSI host with private `struct esp`, sets max target ID, stores device/ops pointers, maps ESP registers from memory resource 0 and DMA registers from memory resource 1, allocates a 16-byte coherent command block, requests the platform IRQ using `scsi_esp_intr`, sets fixed SCSI ID 7 and 20 MHz clock, saves driver data, and calls `scsi_esp_register`. Remove unregisters the ESP core, disables DMA interrupts, frees IRQ and command-block DMA memory, and releases the SCSI host.

DMA operation flow is simple: reset toggles `DMA_RST_SCSI` and enables interrupts; drain waits for `DMA_FIFO_ISDRAIN` to clear; invalidate waits for `DMA_PEND_READ`, disables active/write/count bits, pulses `DMA_FIFO_INV`; send programs ESP transfer count, sets `DMA_ENABLE` and direction, writes DMA address, and issues the ESP DMA command.

## Dependencies
The file depends on Sun3x architecture headers, m68k DMA/DVMA definitions, platform devices, MMIO, coherent DMA allocation, IRQ handling, and the generic ESP SCSI core. It deliberately bypasses normal `readl`/`writel` for DMA registers because the platform treats those as little-endian while Sun3x registers are not.

## Integration Points
The platform driver is named `sun3x_esp` and has alias `platform:sun3x_esp`. It integrates with the ESP core exclusively through `struct esp_driver_ops` and `scsi_esp_register`/`scsi_esp_unregister`. Interrupts are handled by the shared `scsi_esp_intr`.

## Risks
The endian workaround uses volatile pointer dereferences instead of standard I/O accessors, so portability and ordering assumptions are platform-specific. DMA drain/invalidate loops use bounded busy waits and only log on timeout, so hardware that never clears bits may continue in a degraded state. Probe failure cleanup is sensitive because ESP regs, DMA regs, command block, IRQ, and host all have distinct lifetimes.

## Test/Build Signals
Build requires Sun3x/m68k platform support and `esp_scsi` core availability. Runtime signals include successful mapping of two memory resources, IRQ request, `scsi_esp_register`, and SCSI bus discovery. Hardware tests should exercise DMA read/write paths, DMA error reporting, interrupt pending detection, remove cleanup, and endian-correct register access.
