# Research: sources/linux/drivers/scsi/aic7xxx/aic79xx_osm.h

## Purpose

This header defines the Linux OS mapping layer for the AIC79xx driver. It adapts the OS-neutral AHD core to Linux types, byte-order helpers, DMA abstractions, bus-space handles, platform data, SCSI result manipulation, locking, PCI constants, and exported Linux glue prototypes.

## Important APIs/Data Structures

- `ahd_dev_softc_t` maps the core's device handle to `struct pci_dev *`; `ahd_io_ctx_t` maps command context to `struct scsi_cmnd *`.
- `bus_space_tag_t` and `bus_space_handle_t` abstract memory-mapped versus PIO register access.
- `struct ahd_linux_dma_tag` and `bus_dma_segment_t` emulate BSD-style bus DMA tags over Linux coherent DMA.
- `struct ahd_linux_device` tracks per-device queue depth, freeze state, command counts, tag adaptation, timer storage, and ordered-tag starvation avoidance.
- `struct scb_platform_data` is the Linux extension carried by each SCB.
- `struct ahd_platform_data` is the Linux extension carried by each adapter.
- Inline status helpers encode/decode CAM transaction status and SCSI status in `scsi_cmnd->result`.

## Control Flow

The header is included before `aic79xx.h`, so it supplies the core with OS-specific types and macros. Runtime code uses the locking inlines around critical sections, transaction access wrappers during SCB setup/completion, and platform declarations for allocation, interrupt handling, host registration, and PCI attachment.

## Dependencies

It depends on Linux kernel headers for PCI, interrupts, SCSI command/device/host types, SPI transport, DMA addresses, I/O access, and spinlocks. It includes local CAM/SCSI compatibility headers plus `aiclib.h`, then includes the core `aic79xx.h`.

## Integration Points

This file is included by all AIC79xx Linux implementation files in this group. It exposes the bridge between Linux SCSI callbacks in `aic79xx_osm.c`, PCI driver attachment in `aic79xx_osm_pci.c`, core PCI configuration in `aic79xx_pci.c`, and proc support in `aic79xx_proc.c`.

## Risks

The CAM-to-Linux result packing assumes no incompatible use of `scsi_cmnd->result` bits. Bus DMA routines declared here provide a simplified BSD compatibility layer and do not model every Linux DMA constraint. `ahd_dmamap_sync` is intentionally empty for coherent memory, so any future use with streaming mappings would be unsafe. The platform data is shared with interrupt context and must always be protected by the adapter spinlock where required.

## Test/Build Signals

Compilation is the main signal for API drift in Linux SCSI, PCI, and transport headers. Runtime validation includes correct command status reporting, stable locking under interrupt load, valid DMA allocation/free behavior, and successful PCI registration and proc callbacks through the prototypes declared here.
