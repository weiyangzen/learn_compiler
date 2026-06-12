# Research: sources/linux/drivers/scsi/aacraid/linit.c

## Purpose

`linit.c` is the Linux-facing entry module for the AAC RAID driver. It declares module metadata, PCI IDs, adapter identity/quirk tables, the SCSI host template, probe/remove/shutdown flows, sysfs and character-device interfaces, SCSI error handlers, power management, and PCI error recovery.

## Important APIs and Data Structures

- Module/PCI entry points: `aac_init`, `aac_exit`, `aac_probe_one`, `aac_remove_one`, and `aac_shutdown`.
- SCSI host callbacks: `aac_queuecommand`, `aac_biosparm`, `aac_sdev_configure`, `aac_change_queue_depth`, `aac_ioctl`, and the EH callbacks `aac_eh_abort`, `aac_eh_dev_reset`, `aac_eh_target_reset`, `aac_eh_bus_reset`, `aac_eh_host_reset`.
- Resource recovery APIs: `aac_acquire_resources`, `aac_release_resources`, `aac_suspend`, `aac_resume`, and PCI EEH handlers.
- User interfaces: `aac_cfg_open`, `aac_cfg_ioctl`, `aac_cfg_fops`, and host/device sysfs attributes such as `model`, `vendor`, `flags`, `reset_host`, `level`, and `unique_id`.
- Key data structures include `aac_pci_tbl`, `aac_drivers`, `struct aac_driver_ident`, `struct scsi_host_template aac_driver_template`, `struct aac_dev`, `struct aac_cmd_priv`, and `struct aac_hba_map_info`.

## Control Flow

Module load registers the PCI driver and the optional `aac` character device. Probe selects an `aac_driver_ident` entry from `id->driver_data`, enables PCI, sets DMA masks based on quirks, allocates a `Scsi_Host` with embedded `struct aac_dev`, allocates the FIB array, initializes locks and delayed work, then calls the adapter-specific init function. After adapter initialization, it starts `aac_command_thread`, fetches adapter information, applies scatter-gather and channel limits, queries container configuration, initializes AIF handling for SRC firmware, registers the SCSI host, scans devices, and saves PCI state.

SCSI command submission sets the command owner to low-level and delegates to `aac_scsi_cmd`. Device configuration computes queue depth and timeouts from controller mode, container/physical exposure settings, native HBA map entries, and device type. Error handling first tries native HBA TMFs for abort/device/target reset where supported, otherwise marks FIBs for error-handler ownership, checks outstanding commands, or escalates to `aac_reset_adapter`.

Remove/shutdown cancels rescans, removes the SCSI host, stops the command thread, sends shutdown, disables/free IRQs, disables MSI/MSI-X, frees FIB mappings and communication memory, unmaps BARs, releases `fsa_dev`, removes the device from `aac_devices`, and unregisters the char device when the last adapter is gone. Suspend and PCI error recovery block the SCSI host, cancel scans, release interrupts/BAR mappings, then reacquire resources and unblock after recovery.

## Dependencies

This file depends on Linux module, PCI, DMA mask, SCSI midlayer, SCSI EH, sysfs, char-device, mutex/spinlock, kthread, PM, and PCI error recovery APIs. It relies on many driver functions declared in `aacraid.h` and defined outside this file, including adapter initializers from `rx.c`, `rkt.c`, `nark.c`, `sa.c`, and `src.c`; shared communication/reset helpers from `commsup.c`; ioctl and SCSI command helpers; container and adapter information queries; AIF scan workers; and shutdown helpers.

## Integration Points

- The `aac_drivers` table ties PCI IDs to adapter init functions and quirks; this is the main dispatch point into the hardware-specific files in this work item.
- The `scsi_host_template` exposes the driver to the SCSI midlayer and maps SCSI queueing, device setup, ioctls, and EH callbacks into AAC internals.
- Sysfs attributes surface adapter firmware versions, serial numbers, supported flags, queue geometry, and reset controls to userspace.
- The char device uses `aac_do_ioctl` to route management commands to the same adapter context as SCSI ioctl handling.
- Probe/remove and recovery paths call `aac_fib_map_free`, `aac_adapter_ioremap`, `aac_acquire_irq`, `aac_free_irq`, `aac_scan_host`, and adapter operation callbacks selected by the miniport.

## Risks

- Probe error unwinding crosses PCI, SCSI, DMA, IRQ, kthread, BAR mapping, and adapter-specific state; mismatched cleanup can leak resources or free uninitialized state.
- Queue depth logic depends on current container counts, physical exposure settings, and native HBA maps; incorrect calculations can starve devices or exceed firmware capacity.
- EH paths mix native HBA TMFs, FIB timeout marking, and full adapter resets; stale ownership flags can cause commands to complete in the wrong layer.
- Character-device open searches `aac_devices` by minor without a strong hotplug reference model, as noted by local comments.
- Reset and PCI recovery paths must coordinate with scan workers and command-thread state to avoid rescanning while the host is blocked or resources are unmapped.

## Test and Build Signals

Build signals include the SCSI host template matching the target kernel API, valid sysfs attribute declarations, and successful references to all adapter init symbols. Runtime signals include successful PCI bind/unbind for each adapter family, correct DMA mask setup for 31-bit/32-bit/SRC quirks, SCSI host registration and scanning, sysfs readability, char-device ioctl permission behavior, EH recovery on timed-out commands, clean suspend/resume, and successful PCI slot reset recovery.
