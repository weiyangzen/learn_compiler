# Research: sources/linux/drivers/scsi/aic7xxx/aic79xx_osm.c

## Purpose

This file is the Linux operating-system module for the AIC79xx Ultra320 SCSI driver. It connects the OS-neutral AHD core to the Linux SCSI mid-layer, SPI transport class, DMA APIs, module parameters, command submission/completion, error recovery, and module init/exit.

## Important APIs/Data Structures

- Module parameters are parsed through `aic79xx_setup`, including `verbose`, `no_reset`, `allow_memio`, `tag_info`, `global_tag_depth`, IO-cell tuning, `seltime`, and `slowcrc`.
- `aic79xx_driver_template` defines the Linux `scsi_host_template` callbacks: queueing, proc info, abort, device reset, bus reset, target/device allocation, and device configuration.
- `struct ahd_linux_device` is allocated as SPI transport device data and tracks active commands, queue openings, freeze state, tag limits, queue-full history, and periodic ordered-tag counters.
- `struct scb_platform_data` stores per-SCB Linux state: the `ahd_linux_device`, data buffer bus address, transfer length, and sense residual.
- `struct ahd_platform_data` stores Linux host state: target pointers, spinlock, error-handling completion, `Scsi_Host`, IRQ, BIOS address, and mapped memory base.

## Control Flow

Module initialization parses parameters, attaches the SPI transport template, reserves per-device transport data, and registers the PCI driver. PCI probe later calls `ahd_linux_register_host`, which allocates a `Scsi_Host`, initializes bus negotiation/reset behavior, enables interrupts, adds the host, and scans targets.

Command submission enters through `ahd_linux_queue_lck`, maps SCSI DMA, allocates an SCB, fills the hardware SCB with ID/LUN/CDB/tag/negotiation information, builds scatter/gather entries with `ahd_sg_setup`, links the SCB into `pending_scbs`, updates per-device counters, and queues it to the controller. Interrupt completion reaches `ahd_done`, which removes the SCB, unmaps DMA, handles autosense or queue-full status, adapts queue depth, frees the SCB, maps CAM status to Linux result codes, and calls `scsi_done`.

Error recovery uses `ahd_linux_queue_abort_cmd`, `ahd_linux_dev_reset`, and `ahd_linux_bus_reset`. Abort searches pending work, pauses the chip, handles queued, active, or disconnected SCBs, may requeue a task-management SCB, and waits on a completion. Device reset allocates a recovery SCB with `SIU_TASKMGMT_LUN_RESET`. Bus reset calls `ahd_reset_channel`.

Transport setters such as `ahd_linux_set_period`, `ahd_linux_set_width`, `ahd_linux_set_dt`, `ahd_linux_set_iu`, and related PPR option setters update AHD negotiation goals under the adapter lock.

## Dependencies

This file depends on Linux SCSI, SPI transport, PCI, DMA, timer, completion, and spinlock APIs. It includes `aic79xx_osm.h` and `aic79xx_inline.h`, which expose core AHD structures and helper routines. It also depends on core functions declared elsewhere, such as `ahd_get_scb`, `ahd_queue_scb`, `ahd_reset_channel`, `ahd_fetch_transinfo`, `ahd_set_syncrate`, and `ahd_intr`.

## Integration Points

The file is the primary integration point with the Linux SCSI mid-layer and SPI transport sysfs controls. It is called from `aic79xx_osm_pci.c` after PCI configuration. It provides DMA and bus-space wrappers expected by the core driver, calls into PCI init/exit, and exports the proc callbacks implemented in `aic79xx_proc.c`.

## Risks

Queue accounting is delicate: `dev->active`, `dev->openings`, freeze counts, and tag-depth adaptation must stay balanced across normal completion, queue-full throttling, aborts, and reset SCBs. Error recovery manipulates live hardware state while paused and can fail if pending SCB state no longer matches bus state. DMA mapping failure and SCB exhaustion return host-busy paths that must avoid leaks. Transport setters must preserve valid PPR combinations, especially IU requiring DT and wide transfer constraints. `ahd_platform_abort_scbs` is a stub returning zero, so some higher-level abort accounting may rely on other paths.

## Test/Build Signals

Build signals include successful compilation against current Linux SCSI APIs, especially `scsi_host_template`, SPI transport callbacks, queue limits, and DMA helpers. Runtime signals include host registration, target discovery, command I/O, autosense propagation, queue-full throttling, abort/device-reset/bus-reset recovery, SPI transport sysfs negotiation changes, proc info output, and clean module unload without IRQ, mapping, or host reference leaks.
