# Research: sources/linux/drivers/scsi/aic7xxx/aic7xxx_osm.c

## Purpose

This file is the Linux operating-system module layer for the Adaptec AIC7xxx SCSI driver. It adapts the portable `ahc` core to Linux SCSI mid-layer APIs, Linux DMA APIs, Linux module parameters, interrupt handling, SPI transport attributes, and host registration. It does not contain the low-level chip feature table; instead it turns Linux `scsi_cmnd` requests into core driver SCBs, translates core completion status back to Linux result codes, and coordinates error recovery.

## Important APIs/Data Structures

The exported Linux integration surface is `aic7xxx_driver_template`, `ahc_linux_register_host()`, `ahc_linux_isr()`, `ahc_done()`, `ahc_send_async()`, `ahc_platform_alloc()`, `ahc_platform_free()`, `ahc_platform_set_tags()`, and the bus DMA wrapper functions. The static `adapter_tag_info_t` table stores per-controller/per-target tag-depth defaults derived from `CONFIG_AIC7XXX_CMDS_PER_DEVICE`.

The file relies heavily on `struct ahc_softc` from the core driver, `struct scb` and `struct hardware_scb` for command blocks, and `struct ahc_linux_device`/`struct ahc_platform_data` from `aic7xxx_osm.h` for Linux-specific queue state and host state. `aic7xxx_setup()` parses module or boot options such as `tag_info`, `global_tag_depth`, `no_reset`, `periodic_otag`, `allow_memio`, `pci_parity`, and `seltime`.

## Control Flow

Module init attaches a SPI transport template, reserves per-device transport storage for `struct ahc_linux_device`, and initializes PCI/EISA probing. PCI or EISA attachment later calls `ahc_linux_register_host()`, which allocates a `Scsi_Host`, stores the `ahc_softc` pointer in `hostdata`, initializes bus state, enables interrupts, adds the host, and scans targets.

Normal I/O enters through `ahc_linux_queue_lck()`. It locks the adapter, rejects requests while the host queue is frozen, initializes `cmd->result` to `CAM_REQ_INPROG`, and calls `ahc_linux_run_command()`. That function enforces untagged queue serialization when needed, maps the Linux scatterlist with `scsi_dma_map()`, obtains an SCB, fills the hardware SCB fields, copies CDB bytes, builds the AIC scatter/gather list, tracks device openings and active counts, then queues the SCB to the core.

Interrupts run through `ahc_linux_isr()`, which locks the adapter and calls the core `ahc_intr()`. Completed SCBs return through `ahc_done()`: the SCB is removed from pending lists, DMA is unmapped, CAM-style status is normalized, SCSI status is processed, queue depth is adjusted after successful commands or queue-full responses, recovery completions are signaled, and `scsi_done()` is invoked through `ahc_linux_queue_cmd_complete()`.

Error recovery is handled by `ahc_linux_abort()`, `ahc_linux_dev_reset()`, `ahc_linux_bus_reset()`, and the large `ahc_linux_queue_recovery_cmd()`. Recovery searches untagged and pending SCB lists, pauses the controller, determines whether the target command is queued, active, or disconnected, and then either removes it, asserts ATN for an in-flight message, or requeues a disconnected SCB with recovery flags.

## Dependencies

The file depends on Linux SCSI headers, block and module infrastructure, `scsi_transport_spi`, DMA helpers, spinlocks, and PCI/EISA init functions declared in `aic7xxx_osm.h`. It includes `aic7xxx_inline.h` and calls many core functions such as `ahc_alloc`-side initialization helpers, `ahc_reset_channel()`, `ahc_set_syncrate()`, `ahc_set_width()`, `ahc_queue_scb()`, `ahc_free_scb()`, `ahc_fetch_transinfo()`, and diagnostic dump routines.

## Integration Points

The main integration point with Linux is `struct scsi_host_template`. The file also integrates with sysfs/SPI transport through `spi_function_template` setters for offset, period, width, DT, and signalling. The procfs hooks are `ahc_linux_show_info` and `ahc_proc_write_seeprom`, implemented in `aic7xxx_proc.c`. PCI and EISA bus attachment enter through `ahc_linux_pci_init()` and `ahc_linux_eisa_init()`.

## Risks

Queue accounting is delicate: `dev->active`, `dev->openings`, freeze counts, untagged queue membership, and SCB flags must stay consistent across normal completion and recovery. `ahc_platform_abort_scbs()` is a stub here, so host/device queue freeze paths rely on core-side behavior elsewhere and may not abort all Linux-visible requests from this file alone. The recovery path touches live hardware registers while paused and assumes specific sequencer states. Module option parsing mutates global defaults for all adapters. The file uses `GFP_ATOMIC` in several allocation paths and old-style status packing in `cmd->result`, both of which are sensitive to kernel API expectations.

## Test/Build Signals

Build signals include successful compilation of the `aic7xxx` module with the Linux SCSI, SPI transport, PCI, and optional EISA configs selected. Runtime signals include adapter registration, `scsi_scan_host()` discovering targets, successful tagged/untagged command completion, stable queue depth adjustment after `TASK_SET_FULL`, correct `/proc/scsi/aic7xxx` output, and recovery tests showing abort, device reset, and bus reset paths return `SUCCESS` without leaking active SCBs.
