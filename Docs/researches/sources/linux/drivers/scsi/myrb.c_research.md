# Research: sources/linux/drivers/scsi/myrb.c

## Purpose
Implements the Linux SCSI driver for Mylex DAC960/AcceleRAID/eXtremeRAID PCI RAID controllers using the V1 firmware interface. It probes several controller families, initializes mailbox communication, exposes logical RAID volumes and physical devices through SCSI, handles direct controller commands, provides sysfs and raid-class status/control hooks, monitors controller events, and registers a PCI driver.

## Important APIs/Data Structures
Main SCSI integration is `myrb_template`, with `myrb_queuecommand`, `myrb_host_reset`, `myrb_sdev_init`, `myrb_sdev_configure`, `myrb_sdev_destroy`, and `myrb_biosparam`. RAID class integration uses `myrb_raid_functions`, including `myrb_is_raid`, `myrb_get_resync`, and `myrb_get_state`. Command submission uses `struct myrb_cmdblk`, `union myrb_cmd_mbox`, controller command tags `MYRB_DCMD_TAG` and `MYRB_MCMD_TAG`, memory/status mailboxes, `myrb_exec_cmd`, `myrb_exec_type3`, and `myrb_exec_type3D`. Hardware variants are selected through `struct myrb_privdata` instances for DAC960 LA, PG, PD, and P controllers, each providing initialization and interrupt handlers.

## Control Flow
Module init attaches a RAID class template and registers `myrb_pci_driver`. Probe calls `myrb_detect`, which allocates a SCSI host, enables PCI, maps the controller window, invokes the variant-specific hardware initializer, requests IRQ, and returns the HBA. `myrb_get_hba_config` then issues enquiry/config/logical-drive commands, validates firmware versions, fills model/firmware/geometry/queue-depth fields, and reports controller configuration. Mempools and an ordered monitor workqueue are created before `scsi_add_host` and `scsi_scan_host`.

`myrb_queuecommand` routes commands by channel. The last channel is logical RAID volume access handled by `myrb_ldev_queuecommand`, which emulates simple SCSI commands such as inquiry, mode sense, request sense, and read capacity, and translates read/write CDBs into DAC960 read/write mailbox commands with direct or SG DMA. Physical channels use `myrb_pthru_queuecommand`, which builds a DCDB command for pass-through SCSI CDBs. Interrupt handlers locate completed commands by mailbox ID, set status, complete synchronous direct commands, or call `myrb_handle_scsi` to unmap DMA, free DCDB/SG pool objects, translate controller statuses to SCSI results/sense data, and call `scsi_done`.

The monitor work periodically issues enquiry and follow-up commands to consume event logs, update error tables, rebuild progress, logical-drive info, consistency-check status, and background initialization state. Sysfs attributes expose and control RAID state, RAID level, rebuild, consistency check, controller number, model, firmware, and cache flush. Remove flushes cache, cleans up controller resources, tears down pools/workqueue, and unregisters through PCI/module exit.

## Dependencies
Depends on Linux PCI, MMIO/PIO accessors, interrupts, DMA pools and coherent memory, delayed workqueues, SCSI host/device/command APIs, TCQ tags, RAID class, mutexes/spinlocks/completions, unaligned helpers, and command/status/layout definitions from `myrb.h`.

## Integration Points
PCI integration is through `myrb_id_table` and per-device `driver_data` selecting LA/PG/PD/P operations. SCSI integration exposes logical volumes on the synthetic logical channel and physical drives on physical channels with no upper-level driver attach for physical devices. RAID class and sysfs integrate controller state into standard RAID status reporting and user-triggered maintenance actions. Firmware integration occurs through hardware or memory mailboxes, status mailboxes, DCDB pass-through blocks, enquiry/config/rebuild/error-table commands, and family-specific old-command translation for DAC960 P controllers.

## Risks
The remove path calls `myrb_cleanup` before `myrb_destroy_mempools`, while the workqueue and DMA pools can still be related to controller state; ordering is worth careful review for teardown races. Logical and physical command paths have different DMA allocation rules, so failures after `scsi_dma_map` or pool allocation must free exactly what was acquired. Variant interrupt handlers duplicate completion logic and must keep mailbox ID mapping consistent with `scsi_host_find_tag(id - 3)`. Firmware version and old-command translation logic are brittle because unsupported or legacy controllers can report subtly different layouts. Sysfs store methods issue synchronous firmware commands and must not race with removal or monitor work.

## Test/Build Signals
Build with the `myrb` driver and RAID class support. Runtime signals include successful PCI probe for each supported DAC960 family, valid firmware/model logging, SCSI scan showing logical volumes on the logical channel, physical-device initialization without ULD attachment, read/write I/O with single and multi-SG mappings, DCDB pass-through to physical devices, interrupt completion for direct and SCSI commands, host reset, event monitor updates, sysfs rebuild/consistency-check/flush operations, and clean remove after cache flush.
