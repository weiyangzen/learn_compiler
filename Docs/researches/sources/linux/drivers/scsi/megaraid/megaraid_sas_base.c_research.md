# Research: sources/linux/drivers/scsi/megaraid/megaraid_sas_base.c

## Purpose

`megaraid_sas_base.c` is the primary Linux SCSI driver body for Broadcom/Avago/LSI MegaRAID SAS controllers. It binds supported PCI IDs, initializes controller firmware, registers the SCSI host and management character device, builds and submits SCSI/MFI commands, completes firmware replies, handles asynchronous events, manages device discovery, exposes sysfs attributes, and tears down controller resources on remove, shutdown, suspend, or driver unload.

The file supports both legacy MFI adapters and newer Fusion-family adapters through an `instance->instancet` operations table. MFI-specific paths are implemented in this file, while Fusion support is integrated through functions and data structures declared in `megaraid_sas_fusion.h` and used from this base layer.

## Important APIs and Data Structures

- Module parameters configure driver behavior: `max_sectors`, `msix_disable`, `msix_vectors`, `allow_vf_ioctls`, `throttlequeuedepth`, `resetwaittime`, `smp_affinity_enable`, `rdpq_enable`, `dual_qdepth_disable`, `scmd_timeout`, `perf_mode`, `event_log_level`, `enable_sdev_max_qd`, `poll_queues`, and `host_tagset_enable`.
- `megasas_pci_table` lists supported PCI vendor/device IDs and is exported through `MODULE_DEVICE_TABLE`.
- `struct megasas_instance` is the central per-controller soft state. This file initializes and consumes fields for PCI state, SCSI host state, command pools, DMA buffers, reply queues, IRQ contexts, firmware recovery state, device lists, sysfs/debugfs state, SR-IOV heartbeat state, and crash dump state.
- `struct megasas_instance_template` abstracts hardware operations such as `fire_cmd`, `enable_intr`, `disable_intr`, `clear_intr`, `read_fw_status_reg`, `adp_reset`, `check_reset`, `service_isr`, `tasklet`, `init_adapter`, `build_and_issue_cmd`, and `issue_dcmd`.
- MFI command state is represented by `struct megasas_cmd`, `union megasas_frame`, `struct megasas_dcmd_frame`, `struct megasas_io_frame`, `struct megasas_pthru_frame`, DMA frame pools, and the `instance->cmd_list`/`instance->cmd_pool` free list.
- SCSI integration is through `static const struct scsi_host_template megasas_template`, including `queuecommand`, device configure/init/destroy callbacks, error handlers, timeout handling, `map_queues`, and blk-mq poll support.
- Management userspace integration is through the `megaraid_sas_ioctl` character device and `megasas_mgmt_fops`, supporting firmware ioctl and AEN registration ioctls.
- Sysfs host attributes expose firmware crash buffers and state, page size, outstanding command counters, queue-depth control, system register dumps, and RAID map id. Driver attributes expose version, release date, event/device-change support, debug level, NVMe encapsulation support, and PCI lane margining support.

## Control Flow

Driver load begins in `megasas_init`. It adjusts feature defaults for kdump, initializes global support flags, registers the management character device, initializes debugfs, registers the PCI driver, and creates driver sysfs attributes. Driver unload in `megasas_exit` removes those attributes, unregisters PCI, removes debugfs, and unregisters the character device.

PCI attach begins in `megasas_probe_one`. The probe path rejects selected non-secure Aero device IDs, optionally clears MSI-X for kdump, enables PCI memory access, allocates a `Scsi_Host`, initializes `struct megasas_instance`, categorizes the adapter with `megasas_set_adapter_type`, and calls `megasas_init_fw`. After firmware initialization it stores PCI drvdata, inserts the instance into `megasas_mgmt_info`, attaches to the SCSI mid-layer with `megasas_io_attach`, scans devices, starts AEN registration, sets up debugfs, and initializes SR-IOV LD/VF affiliation if needed.

Firmware initialization in `megasas_init_fw` maps the controller BAR, selects the hardware template, transitions firmware to ready, initializes locks and queues, sets DMA masks, allocates controller memory and DMA buffers, configures MSI-X/INTx and reply maps, starts tasklet/IRQ handling, initializes either MFI or Fusion firmware, enables interrupts, builds JBOD/LD/PD device maps, derives max-sector and queue-depth limits, initializes SR-IOV heartbeat, and starts the Fusion watchdog when applicable.

SCSI I/O enters at `megasas_queue_command`. It rejects commands during unload, fault, recovery, missing per-device state, deleted logical targets, invalid logical LUNs, and unsupported sync-cache cases. Valid commands are passed to the template `build_and_issue_cmd`; the MFI path uses `megasas_build_and_issue_cmd`, which obtains a command, builds either a logical-drive I/O frame or pass-through DCDB frame, maps SGLs, records `scmd`, increments `fw_outstanding`, and posts the command with the template `fire_cmd`.

Interrupt completion flows through `megasas_isr`, `megasas_deplete_reply_queue`, and the tasklet `megasas_complete_cmd_dpc`. Reply contexts index `instance->cmd_list`; `megasas_complete_cmd` then interprets MFI command type/status, completes internal waiters, services AENs, updates RAID/JBOD maps for special DCMD completions, unmaps SCSI DMA, calls `scsi_done`, decrements outstanding counts, and returns commands to the pool.

Error recovery and timeout handling use `megasas_reset_timer`, `megasas_reset_bus_host`, `megasas_generic_reset`, `megasas_wait_for_outstanding`, `megasas_do_ocr`, `process_fw_state_change_wq`, and Fusion-specific reset helpers. The MFI path can defer outstanding commands, reset firmware, reinitialize queues, reissue deferred commands, or kill the HBA on unrecoverable failures.

Asynchronous event notification is registered by `megasas_start_aen` and `megasas_register_aen`. When an event DCMD completes, `megasas_service_aen` wakes poll/fasync users and schedules `megasas_aen_polling`; that work item decodes the event, updates PD/LD device lists, adds/removes SCSI devices, and re-registers AEN.

Remove/shutdown/power-management paths quiesce the adapter. `megasas_detach_one`, `megasas_shutdown`, `megasas_suspend`, and `megasas_resume` coordinate heartbeat timers, Fusion watchdogs, crash dump buffers, SCSI host removal, cache flush and controller shutdown DCMDs, IRQ teardown/recreation, firmware reinitialization, and resource release.

## Dependencies

- Linux kernel PCI, SCSI, block-mq, DMA, IRQ, workqueue, tasklet, timer, mutex/spinlock, sysfs, char-device, poll/fasync, uaccess, compat, and power-management APIs.
- SCSI headers for `struct scsi_cmnd`, `struct scsi_device`, `struct Scsi_Host`, host templates, queue limits, error handling, command completion, and device add/remove.
- Local headers `megaraid_sas.h` and `megaraid_sas_fusion.h` provide controller structures, firmware command opcodes, RAID map helpers, PCI IDs, constants, and Fusion function prototypes.
- Cross-file Fusion hooks include functions such as `megasas_ioc_init_fusion`, `megasas_reset_fusion`, `megasas_build_ldio_fusion`, `megasas_return_cmd_fusion`, `megasas_release_fusion`, `megasas_fusion_start_watchdog`, `megasas_fusion_stop_watchdog`, map sync helpers, task abort/target reset helpers, and blk-mq poll support.
- Debugfs lifecycle hooks are declared externally in this file and implemented in `megaraid_sas_debugfs.c`: `megasas_init_debugfs`, `megasas_exit_debugfs`, `megasas_setup_debugfs`, and `megasas_destroy_debugfs`.

## Integration Points

- PCI core integration uses `struct pci_driver megasas_pci_driver` with probe, remove, shutdown, and PM callbacks.
- SCSI mid-layer integration uses `scsi_host_alloc`, `scsi_add_host`, `scsi_scan_host`, `scsi_add_device`, `scsi_remove_device`, and the `megasas_template` callback table.
- Block-mq integration maps hardware queues with `megasas_map_queues`, handles poll queues, and optionally enables shared host tagsets for Fusion adapters.
- Userspace management integration is the `megaraid_sas_ioctl` char device, firmware ioctl path, AEN ioctl path, poll/fasync notification, and compat ioctl conversion.
- Sysfs integration appears at both host and driver levels for crash dump retrieval, queue-depth control, register dumps, version/support flags, and debug level control.
- Debugfs integration creates per-adapter diagnostic files after probe and removes them during detach.
- Firmware integration is primarily via DCMDs, MFI frames, Fusion request descriptors, DMA buffers, firmware status registers, reply queues, AEN event logs, LD/PD target lists, crash dump properties, and SR-IOV heartbeat/affiliation commands.

## Risks

- The file coordinates hardware, firmware, SCSI, IRQ, DMA, and userspace state; ordering bugs during probe failure, remove, suspend, resume, or OCR can leak DMA buffers, leave IRQs active, or expose stale instance pointers.
- Command lifecycle correctness depends on list locking, `sync_cmd`, `scmd`, `cmd_status_drv`, `fw_outstanding`, and Fusion/MFI differences. Returning or reissuing a command in the wrong state can corrupt completion or leak commands from the pool.
- Timeout handling deliberately unlocks and relocks `reset_mutex` around Fusion resets in some DCMD paths. Any new caller must preserve the assumptions that prevent PCI access during OCR.
- `megasas_mgmt_fw_ioctl` copies user-provided frames and SGLs into DMA buffers. Bounds checks around SGE count, command type, sense offset, compat pointers, and DMA address width are security-sensitive.
- AEN and hotplug work update device lists while SCSI devices may be concurrently removed, reset, or rescanned. The reset mutex and device reference handling are critical.
- Adapter-type conditionals are dense. New PCI IDs, firmware capabilities, or queue modes must be wired into adapter classification, interrupt setup, DMA mask policy, firmware init, and teardown consistently.
- Some diagnostic helpers dump register or command details and are intended for failure paths; calling them in hot paths or under the wrong locks could add latency or expose incomplete state.

## Test and Build Signals

- Build coverage is controlled by normal kernel module compilation of `megaraid_sas`; this file defines `MODULE_LICENSE`, `MODULE_VERSION`, `MODULE_AUTHOR`, `MODULE_DESCRIPTION`, `module_init`, and `module_exit`.
- PCI binding is validated at compile time through `MODULE_DEVICE_TABLE(pci, megasas_pci_table)` and at runtime by successful `pci_register_driver` and probe.
- SCSI integration build signals include successful construction of `megasas_template`, host attributes via `ATTRIBUTE_GROUPS(megaraid_host)`, and compatibility with the current SCSI callback signatures, including `sdev_configure` and timeout return types.
- Runtime success signals include logs from firmware transition to ready, adapter init completion, MSI-X/RDPQ queue setup, device-list DCMD success, SCSI host scan, AEN registration, and debugfs setup.
- Runtime failure signals are explicit in probe/init labels and logs: BAR request/ioremap failure, DMA mask failure, command/frame allocation failure, firmware init failure, IRQ setup failure, device-list query failure, AEN start failure, and watchdog/heartbeat failure.
- No standalone unit tests are present in this source file. Practical validation requires kernel build testing plus hardware or emulated-controller exercise of probe, I/O, ioctl, AEN hotplug, reset/OCR, suspend/resume, remove, and unload paths.
