# Research: sources/linux/drivers/scsi/esas2r/esas2r_main.c

## Purpose

`esas2r_main.c` is the Linux-facing core of the ESAS2R SCSI driver. It declares module metadata, PCI IDs, module parameters, the SCSI host template, PCI probe/remove, module init/exit, sysfs binary attributes, proc ioctl plumbing, SCSI queueing and error handling, request allocation/completion, timer/tasklet dispatch, target hotplug work, firmware event reporting, endian conversion helpers, and request-status translation.

## Important APIs and Data Structures

Key entry points include `esas2r_probe`, `esas2r_remove`, `esas2r_init`, `esas2r_exit`, `esas2r_queuecommand`, `esas2r_eh_abort`, `esas2r_host_reset`, `esas2r_bus_reset`, `esas2r_device_reset`, `esas2r_target_reset`, `esas2r_show_info`, `esas2r_info`, `esas2r_proc_ioctl`, `esas2r_alloc_request`, `esas2r_free_request`, `esas2r_complete_request_cb`, `esas2r_adapter_tasklet`, `esas2r_kickoff_timer`, `esas2r_queue_fw_event`, `esas2r_target_state_changed`, and `esas2r_req_status_to_error`.

Important data structures are the global `esas2r_adapters[MAX_ADAPTERS]`, the embedded `struct esas2r_adapter` in SCSI host private data, `struct esas2r_request`, `struct esas2r_sg_context`, `struct esas2r_target`, and `struct esas2r_fw_event_work`. The file defines sysfs `bin_attribute`s for `fw`, `fs`, `vda`, `hw`, `live_nvram`, and `default_nvram`.

Module parameters tune S/G resources, request counts, queue depth, maximum sectors, and interrupt mode: `sgl_page_size`, `num_sg_lists`, `sg_tablesize`, `num_requests`, `num_ae_requests`, `cmd_per_lun`, `can_queue`, `esas2r_max_sectors`, and `interrupt_mode`.

## Control Flow

Module initialization clamps module parameters to supported ranges, clears the global adapter table, and registers `esas2r_pci_driver`. Probe enables the PCI device, allocates a `Scsi_Host` large enough for an adapter and request array, configures SCSI host limits, sets bus mastering, calls adapter initialization, stores driver data, registers the SCSI host, enables firmware events, scans the host, and creates sysfs binary files.

SCSI I/O enters `esas2r_queuecommand`. It rejects degraded-mode adapters, allocates a request, copies CDB, target, LUN, sense buffer, length, and direction flags, maps the command S/G list with `scsi_dma_map`, builds the firmware S/G list through `get_physaddr_from_sgc`, starts the request, and returns ownership to the firmware path. Completion unmaps DMA, translates firmware request status into SCSI result and residual, calls `scsi_done`, and frees the request.

Error handling can remove pending requests, send firmware task-management requests for active commands, issue host/bus resets, or send device/target resets. Reset paths wait for firmware flags or task-management status to clear and fail if the adapter enters degraded mode.

The timer callback schedules the adapter tasklet every 100 ms. The tasklet services timer ticks, pending interrupts, and deferred tasks, rescheduling itself if more work remains. Firmware events are queued as delayed work, then add/remove SCSI devices or log VDA asynchronous events outside interrupt context.

## Dependencies

This file includes `esas2r.h` and depends on Linux PCI, SCSI mid-layer, sysfs binary attributes, procfs, character device registration, timers, tasklets, delayed work, spinlocks, DMA mapping, wait/sleep helpers, and endian conversion APIs.

It calls many ESAS2R helper functions declared outside this file, including adapter initialization/teardown, low-level interrupt handling, firmware start/reset helpers, S/G builders, NVRAM defaults, ioctl backends from `esas2r_ioctl.c`, VDA/event helpers from `esas2r_vda.c`, and target database helpers from `esas2r_targdb.c`.

## Integration Points

The primary integration point is `driver_template`, the `scsi_host_template` that exposes queuecommand, ioctl, proc info, queue depth, and all major SCSI EH callbacks. PCI integration is through `esas2r_pci_table` and `esas2r_pci_driver`.

Sysfs integration exposes binary files that delegate to the ioctl/firmware helper functions. Proc/character-device integration exposes `ATTOnode` under the SCSI proc directory and routes ioctls into `esas2r_ioctl_handler`.

Target hotplug integrates firmware target-state notifications with SCSI device add/remove calls. Firmware asynchronous events integrate with kernel logging through `esas2r_log` and `esas2r_log_hexdump`.

## Risks

Probe error unwinding is partial in visible paths: some failures return after `pci_enable_device` or adapter initialization without obviously undoing every earlier resource in this file, so correctness depends on helper cleanup elsewhere.

`esas2r_info` lazily registers a global character device and proc node tied to the first host, which is sensitive in multi-adapter and hot-remove scenarios.

SCSI EH waits poll firmware status with sleeps and can retry indefinitely on `RS_BUSY` for device/target reset. Busy firmware during flash or degraded transitions can stretch recovery time.

The S/G physical-address helper assumes the caller consumes segments monotonically and does not skip forward. Unexpected S/G cursor movement returns zero length and can make request building fail.

Firmware event delayed work stores target IDs or event payloads in fixed-size buffers. Event ordering around `fw_events_off`, adapter removal, and target database updates depends on locks and queue cleanup outside this file.

## Test and Build Signals

Build signals include successful PCI driver registration, valid SCSI host template fields, valid sysfs `bin_attribute` definitions, correct proc ops for configured kernel APIs, and no type mismatches in queuecommand or timer/tasklet signatures.

Runtime validation should cover PCI probe/remove, SCSI scan, sysfs binary file creation and removal through adapter teardown, normal READ/WRITE I/O, DMA map failures, queue-full/resource failures, abort of queued and active commands, host/bus/device/target resets, periodic timer/tasklet service, target add/remove events, VDA asynchronous event logging, proc ioctl routing, and degraded-mode behavior.
