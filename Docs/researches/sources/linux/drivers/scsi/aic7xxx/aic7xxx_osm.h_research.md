# Research: sources/linux/drivers/scsi/aic7xxx/aic7xxx_osm.h

## Purpose

This header is the Linux OS abstraction boundary for the AIC7xxx driver. It presents Linux-specific types, byte-order helpers, DMA abstractions, register I/O declarations, lock helpers, PCI/EISA declarations, proc hooks, SCSI transaction wrappers, and platform data structures expected by the portable `ahc` core.

## Important APIs/Data Structures

`struct ahc_linux_device` is the per-SCSI-device queue state used by `aic7xxx_osm.c`. It records active commands, available openings, freeze count, total issued commands, adaptive tag-depth counters, queue flags, maximum tags, and ordered-tag starvation prevention counters.

`struct scb_platform_data` is per-SCB Linux state: the associated `ahc_linux_device`, buffer bus address, transfer length, and autosense residual. `struct ahc_platform_data` is per-adapter Linux state: target pointers, spinlock, host queue freeze count, error-handler completion, `Scsi_Host`, IRQ number, BIOS address, and memory BAR address.

The header declares DMA compatibility functions such as `ahc_dma_tag_create()`, `ahc_dmamem_alloc()`, and `ahc_dmamap_load()`. It defines `bus_space_tag_t`, `bus_space_handle_t`, `bus_dma_segment_t`, and `bus_dma_tag_t` to let the core use FreeBSD-like bus/DMA vocabulary while the implementation maps to Linux APIs.

## Control Flow

This file does not execute control flow itself, but its inline wrappers shape common paths. `ahc_lockinit()`, `ahc_lock()`, and `ahc_unlock()` define the adapter lock discipline around core operations. Transaction status helpers read and write Linux `scsi_cmnd->result` fields using CAM status in the high word and SCSI status in the low word until completion translation. Residual and sense-residual helpers route transfer accounting into Linux SCSI helper APIs or SCB platform data.

PCI helpers expose generic config-space calls plus inline bus/slot/function accessors. When PCI support is disabled, inline stubs keep the rest of the driver buildable. EISA support follows the same pattern.

## Dependencies

The header includes Linux kernel types, PCI, interrupts, modules, slab allocation, byte-order and I/O headers, and Linux SCSI mid-layer headers. It then includes the driver's shared CAM, queue, SCSI message, and aiclib headers before including `aic7xxx.h`. Those dependencies mean this header is not a small public API; it is the central binding layer between Linux and the portable core.

## Integration Points

The file integrates with Linux by aliasing `ahc_dev_softc_t` to `struct pci_dev *` and `ahc_io_ctx_t` to `struct scsi_cmnd *`. It exports `aic7xxx_driver_template`, `aic7xxx_allow_memio`, and `aic7xxx_verbose` for the PCI and proc files. It declares `ahc_linux_register_host()`, `ahc_linux_isr()`, `ahc_done()`, `ahc_platform_set_tags()`, `ahc_platform_abort_scbs()`, `ahc_send_async()`, and proc support functions used across the driver files.

## Risks

The compatibility layer packs multiple semantics into Linux fields, especially `cmd->result`, so mistakes in bit shifting can surface as wrong error handling. `ahc_dmamap_sync()` is a no-op with a comment noting uncertainty around coherent memory and memory barriers. The bus-space abstraction supports both memory-mapped I/O and PIO, and callers must ensure `ahc->tag` and `ahc->bsh` are initialized consistently. The header's stub behavior under disabled PCI/EISA configs changes probing behavior at compile time.

## Test/Build Signals

Build signals include successful inclusion from `aic7xxx_osm.c`, `aic7xxx_osm_pci.c`, `aic7xxx_pci.c`, and `aic7xxx_proc.c` under relevant kernel configs. Runtime signals include correct locking under interrupts, correct DMA allocation and unmapping, valid `Scsi_Host` registration, and accurate SCSI result/status propagation through the inline helpers.
