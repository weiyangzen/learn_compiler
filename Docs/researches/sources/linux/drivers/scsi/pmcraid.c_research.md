# Research: sources/linux/drivers/scsi/pmcraid.c

## Purpose
`pmcraid.c` is the PMC Sierra MaxRAID PCI SCSI low-level driver. It binds PCI device `PCI_DEVICE_ID_PMC_MAXRAID`, initializes adapter DMA/interrupt/control resources, exposes virtual sets and selected enclosure/GSCSI resources to the SCSI mid-layer, handles command submission/completion, and provides management surfaces through a per-adapter character device, sysfs attributes, and generic netlink AEN events.

## Important APIs/Data Structures
- Module parameters: `log_level`, `debug`, and `disable_aen` tune IOASC logging, debug printing, and async event notification.
- `pmcraid_pci_table` and `pmcraid_driver` connect the driver to PCI probe/remove/shutdown and PM callbacks.
- `pmcraid_host_template` supplies the SCSI callbacks: `queuecommand`, EH abort/device/bus/target/host reset handlers, `sdev_init`, `sdev_configure`, `sdev_destroy`, queue-depth changes, queue limits, and host attributes.
- Command lifecycle helpers include `pmcraid_get_free_cmd()`, `pmcraid_return_cmd()`, `_pmcraid_fire_command()`, `pmcraid_send_cmd()`, `pmcraid_build_ioadl()`, `pmcraid_io_done()`, and `pmcraid_error_handler()`.
- Reset/control paths are centered on `pmcraid_ioa_reset()`, `pmcraid_reset_reload()`, `pmcraid_reset_bringup()`, `pmcraid_reset_bringdown()`, `pmcraid_initiate_reset()`, `pmcraid_soft_reset()`, `pmcraid_start_bist()`, and `pmcraid_reset_alert()`.
- Async firmware notifications use HCAM commands through `pmcraid_init_hcam()`, `pmcraid_process_ccn()`, `pmcraid_process_ldn()`, `pmcraid_handle_config_change()`, and `pmcraid_handle_error_log()`.
- Management surfaces include `pmcraid_fops`, `pmcraid_chr_ioctl()`, `PMCRAID_IOCTL_RESET_ADAPTER`, host sysfs attributes `log_level`, `drv_version`, and `adapter_id`, plus generic netlink family `pmcraid_event_family`.

## Control Flow
Module load allocates a character-device major range, registers the device class, registers the `pmcraid` generic-netlink family, then registers the PCI driver. Probe enables PCI, maps BAR 0, sets DMA masks, allocates a SCSI host, initializes the per-adapter `pmcraid_instance`, registers interrupts, allocates command/control/HCAM/config buffers, determines reset type, brings the IOA to operational state, registers the host with SCSI, scans it, creates `/dev/pmcsasN`, and schedules the worker to expose resources.

Normal I/O starts in `pmcraid_queuecommand_lck()`: it rejects dead/resetting adapters, completes unsupported `SYNCHRONIZE_CACHE` locally, obtains a command block, copies the CDB, sets the firmware resource handle and HRRQ id, maps SCSI scatterlists into IOADL descriptors, and writes the IOARCB address to the IOARRIN register. Interrupt handlers read adapter status, handle error/transition bits, and schedule a tasklet. `pmcraid_tasklet_function()` drains HRRQ entries, removes each command from the pending list, cancels timers, decrements outstanding count, and invokes the command's completion callback.

Error flow converts firmware IOASC/IOASA status into SCSI result and sense data. For check-condition and bus-status errors it may copy autosense, issue `REQUEST_SENSE`, or send `CANCEL_ALL_REQUESTS`; for adapter-level errors it starts the reset state machine. The reset state machine blocks SCSI requests, unregisters HCAMs when needed, tries soft reset or hard reset/BIST, fails outstanding commands, re-identifies HRRQ buffers, re-queries configuration, sets timestamp/supported-device state, re-registers HCAMs, unblocks requests, and wakes waiters.

Config-change HCAMs update resource lists under `resource_lock` and schedule `worker_q`. The worker removes deleted devices with `scsi_remove_device()` and adds new exposed resources with `scsi_add_device()`. Remove/shutdown tears down the char device and SCSI host, blocks requests, shuts down the IOA, disables interrupts, kills tasklets, releases DMA buffers and PCI regions, and drops the SCSI host.

## Dependencies
- Local header `pmcraid.h` defines firmware request/response formats, constants, ioctl structures, resource state, and the `pmcraid_instance`/`pmcraid_cmd` layouts.
- SCSI mid-layer APIs provide host registration, command queueing, DMA mapping, EH callbacks, scan/add/remove device operations, sense handling, and request blocking.
- PCI, DMA pool, IRQ/MSI-X, tasklet, workqueue, timer, cdev, sysfs, capability, and generic netlink kernel APIs are all used.
- Firmware-facing dependencies are MMIO doorbells/status registers, HRRQ response queues, IOARCB/IOADL/IOASA DMA layouts, HCAM command formats, and IOASC status encodings.

## Integration Points
- PCI integration happens through `pci_register_driver()` and adapter-specific `pmcraid_chip_details`.
- SCSI integration happens through `scsi_host_alloc()`, `scsi_add_host()`, `scsi_scan_host()`, host template callbacks, and per-device `hostdata` pointing to `pmcraid_resource_entry`.
- User-space management integrates through `/dev/pmcsasN`, `PMCRAID_IOCTL_RESET_ADAPTER`, `CAP_SYS_ADMIN` gating, fasync registration, host sysfs attributes, and generic-netlink multicast AEN events.
- Firmware integration is direct: command blocks are DMA-visible, HRRQ buffers are registered with `PMCRAID_IDENTIFY_HRRQ`, and adapter state/config changes are reported through HCAM CCN/LDN commands.

## Risks
- The driver is highly concurrent: interrupt/tasklet paths, SCSI EH threads, timers, worker queue, ioctl reset, suspend/resume, and remove all interact with shared command/resource/reset state.
- Reset sequencing is stateful and reuses a single reset command block; incorrect state transitions can leak command blocks, leave requests blocked, or double-complete commands.
- DMA address constraints are subtle: coherent control blocks must be 32-bit addressable while streaming data can use a wider mask.
- Resource exposure depends on firmware version-specific interpretation of VSET target IDs and hidden bits.
- Several paths assume valid `hostdata`/resource pointers after asynchronous config changes; deletion and reset races are important review targets.
- IOASC handling determines retry, sense, bus reset, and no-connect behavior; wrong mappings can cause data loss or endless retries.

## Test/Build Signals
- Build signals come from compiling this file with its header, SCSI, PCI, netlink, char-device, DMA, and interrupt APIs enabled.
- Runtime bring-up signals are probe success, successful IOA reset/bring-up, HRRQ identification, query-config completion, `scsi_add_host()`/`scsi_scan_host()` success, and `/dev/pmcsasN` creation.
- I/O signals include queuecommand submission, HRRQ completions, correct `scsi_done()` behavior, DMA map/unmap balance, and SCSI EH reset success.
- Management signals include readable host sysfs attributes, `PMCRAID_IOCTL_RESET_ADAPTER` behavior, and generic-netlink AEN multicast for CCN/LDN/state events.
