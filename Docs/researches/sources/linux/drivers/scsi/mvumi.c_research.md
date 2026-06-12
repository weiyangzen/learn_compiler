# Research: sources/linux/drivers/scsi/mvumi.c

## Purpose
Implements the Marvell UMI PCI SCSI host driver for MV9143 and MV9580 controllers. It maps device BARs, handshakes with firmware, allocates inbound/outbound command-list resources, queues SCSI CDBs to firmware, completes responses from outbound lists, handles hotplug/event notifications, supports reset and power management, and registers the PCI driver.

## Important APIs/Data Structures
The main SCSI-facing API is `mvumi_template`, with `mvumi_queue_command`, `mvumi_timed_out`, `mvumi_host_reset`, `mvumi_sdev_configure`, and `mvumi_bios_param`. PCI lifecycle APIs are `mvumi_probe_one`, `mvumi_detach_one`, `mvumi_shutdown`, `mvumi_suspend`, and `mvumi_resume`. Command flow uses `struct mvumi_cmd`, `struct mvumi_msg_frame`, `struct mvumi_rsp_frame`, tag-stack helpers, `mhba->tag_cmd`, `waiting_req_list`, and firmware outstanding counters. Hardware variation is captured by `struct mvumi_instance_template` instances for 9143 and 9580, selecting inbound/outbound list accounting and host reset behavior.

## Control Flow
Probe enables PCI, sets DMA master/mask, allocates a `Scsi_Host`, initializes lists/locks/wait queues, then calls `mvumi_init_fw`. Firmware init requests regions, maps BARs, selects the chip instance template, configures register pointers, allocates a coherent handshake page, starts firmware through `mvumi_start`, processes the multi-page handshake, allocates command objects, registers an IRQ, enables interrupts, and attaches to the SCSI mid-layer with `mvumi_io_attach`.

`mvumi_queue_command` obtains a command from `cmd_pool`, builds a firmware frame from the SCSI CDB and SGL in `mvumi_build_frame`, stores the command in the per-SCSI private area, and calls `fire_cmd`. `mvumi_fire_cmd` moves waiting commands into available inbound-list entries, assigns tags and request IDs in `mvumi_send_command`, and rings the inbound write pointer. Interrupts call `mvumi_clear_intr`, process doorbell events, copy outbound responses with `mvumi_receive_ob_list_entry`, and then `mvumi_handle_clob` releases tags, decrements outstanding counts, and completes either SCSI commands or synchronous internal commands.

Device discovery uses a kernel thread, `mvumi_rescan_bus`, which wakes on `pnp_count`, issues internal inquiry commands, compares WWIDs, and adds/removes SCSI devices. Firmware event notifications schedule work via `mvumi_launch_events` and `mvumi_scan_events`; bus-change notifications wake the scan thread. Remove and shutdown paths stop scanning, detach devices, remove the SCSI host, flush cache through internal commands, disable interrupts, free IRQs, release firmware resources, and disable PCI.

## Dependencies
Depends on Linux PCI, interrupt, DMA coherent allocation, scatterlist/SCSI DMA helpers, SCSI host/device/mid-layer APIs, kthreads, workqueues, wait queues, mutexes, atomics, MMIO accessors, timekeeping, and local protocol definitions from `mvumi.h`. The driver depends on firmware obeying the UMI handshake, command-list, tag/request-id, and event formats.

## Integration Points
Integrates with the PCI core through `mvumi_pci_driver` and PCI IDs for MV9143/MV9580. Integrates with the SCSI mid-layer through `scsi_host_alloc`, `scsi_add_host`, `scsi_add_device`, `scsi_remove_device`, `scsi_done`, timeout handling, and host reset callbacks. Firmware-facing integration is through BAR-mapped registers, doorbells, inbound/outbound lists, internal CDBs for inquiry/events/flush, and chip-specific register offsets in `mvumi_cfg_hw_reg`.

## Risks
Tag management is guarded by `host_lock`; timeout and interrupt completion paths both release tags and command ownership, so double release or stale `tag_cmd` entries are key risks. `mvumi_issue_blocked_cmd` uses synchronous waits and even `BUG_ON` for an overlapping internal command, making internal-command serialization important. Handshake page processing directly sizes queues and frame formats; bad firmware data can lead to allocation or list-depth mismatches. Hotplug handling mixes direct event work, scan thread operations, and SCSI device references, so locking around `device_lock` and `sas_discovery_mutex` is important. Resume reinitializes mappings and firmware state, and any mismatch with resources allocated at probe can break post-resume I/O.

## Test/Build Signals
Build with the Marvell UMI SCSI driver enabled and verify both PCI IDs compile through the common code. Runtime tests should cover probe/handshake on MV9143 and MV9580, SCSI read/write with and without scatterlists, command timeout cleanup, host reset, internal inquiry/event/flush commands, hotplug add/remove, remove while commands are idle, suspend/resume, and interrupt paths for doorbell, outbound completion, and parity/error conditions.
