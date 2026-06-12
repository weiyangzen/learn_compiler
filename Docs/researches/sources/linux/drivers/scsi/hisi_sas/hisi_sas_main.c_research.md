# Research: sources/linux/drivers/scsi/hisi_sas/hisi_sas_main.c

## Purpose
This file implements the common HiSilicon SAS driver core shared by hardware versions. It handles libsas integration, task queueing, DMA mapping, slot/device allocation, PHY events, device discovery/removal, resets, error handling, memory allocation, firmware/property parsing, platform probe/remove, debugfs globals, and module transport registration.

## Important APIs/Data Structures
Key exported APIs include `hisi_sas_get_ata_protocol()`, `hisi_sas_sata_done()`, `hisi_sas_get_prog_phy_linkrate_mask()`, `to_hisi_sas_port()`, `hisi_sas_stop_phys()`, `hisi_sas_slot_task_free()`, `hisi_sas_sync_cqs()`, `hisi_sas_sync_poll_cqs()`, `hisi_sas_sdev_init()`, `hisi_sas_sdev_configure()`, scan callbacks, PHY event APIs, reset prepare/done APIs, allocation/free APIs, firmware info parsing, `hisi_sas_probe()`, and `hisi_sas_remove()`. Static control points include `hisi_sas_queue_command()`, device found/gone callbacks, TMF/reset helpers, internal abort handling, and the `hisi_sas_transport_ops` libsas function table.

## Control Flow
Probe allocates a SCSI host and `hisi_hba`, reads firmware properties, maps registers, allocates coherent queue/table/slot memory, installs libsas PHY/port arrays, preinitializes interrupts, adds the SCSI host, registers the SAS HA, calls hardware init, and scans. Task execution validates device/port/reset state, selects a delivery queue from blk-mq tags or CPU mapping, maps data and protection SG lists, allocates a slot tag, initializes command/status buffers, dispatches protocol-specific hardware preparation callbacks, marks the slot ready with a memory barrier, and starts delivery. Completions free slots through `hisi_sas_slot_task_free()`, unmapping DMA and returning tags. PHY event work reports link-up/down/broadcast changes to libsas and coordinates timers for PHY-up timeouts. Reset flow blocks SCSI requests, waits for commands, sets reject/reset flags, calls hardware soft reset, re-enables PHYs, refreshes port IDs, reinitializes devices, unblocks requests, and rescans topology.

## Dependencies
The file depends on `hisi_sas.h`, Linux SCSI midlayer, libsas, libata, blk-mq, DMA mapping, async work, timers, workqueues, debugfs, platform devices, clocks, syscon/regmap, and hardware callbacks supplied by version-specific modules.

## Integration Points
`hisi_sas_transport_ops` is the main libsas interface for discovery, task execution, PHY control, aborts, resets, query, HA clear, port formation, GPIO, and abort timeout. Hardware versions integrate via `struct hisi_sas_hw`. SCSI host callbacks use exported scan, configure, init, and host reset functions. Platform drivers call `hisi_sas_probe()`/`hisi_sas_remove()`.

## Risks
Concurrency is high: task state locks, device locks, DQ locks, CQ synchronization, semaphores, reset flags, timers, and workqueue callbacks must stay ordered. Internal abort timeout can queue controller reset and must avoid semaphore recursion in device-gone paths. Slot tag allocation splits reserved internal tags from blk-mq request tags; misuse can exhaust tags or free wrong slots. Reset and PHY-down paths intentionally ignore some link flutters, which risks delayed failure reporting if hardware state is wrong.

## Test/Build Signals
Build signals include successful base driver linkage with hardware-version modules and libsas exports. Runtime signals include property parsing for `sas-addr`, `phy-count`, and `queue-count`; successful DMA allocation; `sas_register_ha()` and `scsi_scan_host()` success; stable task delivery/completion; successful abort/TMF/reset paths; and debugfs snapshot creation when enabled.
