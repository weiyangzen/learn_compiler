# Research: sources/linux/drivers/scsi/isci/host.h

## Purpose

`host.h` declares the central ISCI controller object and host-facing controller API. It connects the PCI-level host state, SCI controller state machine, libsas host objects, PHY/port arrays, DMA tables, completion queues, request/tag management, remote-node allocation, power-control queueing, cable selection, and GPIO support.

## Important APIs and Data Structures

`struct isci_host` is the primary controller state. It embeds the SCI state machine, user/OEM parameters, port-configuration agent, remote-device lookup table, remote-node allocator, power-control state, task-context and remote-node-context DMA tables, completion queue, unsolicited-frame control, PHY-start timers, interrupt coalescing settings, SMU/SCU register bases, TCI pool, physical PHY and port arrays, libsas `sas_ha_struct`, PCI device pointer, flags, wait queue, tasklet, spinlock, request table, and remote-device storage.

`struct sci_power_control` tracks staggered direct-attached disk spin-up through a timer, wait/grant counters, and per-PHY requester slots. `struct sci_port_configuration_agent` records configured and ready PHY masks, valid port ranges, configuration timer state, and link-up/link-down callbacks.

The public API includes controller lifecycle (`isci_host_init`, `isci_host_start`, `isci_host_deinit`, `sci_controller_transition_to_ready`), interrupt/tasklet helpers (`isci_host_completion_routine`, `sci_controller_disable_interrupts`), I/O (`sci_controller_start_io`, `sci_controller_continue_io`, `sci_controller_complete_io`, `sci_controller_terminate_request`, `sci_controller_start_task`), tag management (`isci_alloc_tag`, `isci_free_tag`, `isci_tci_free`, `sci_request_by_tag`), remote-node allocation, frame release/copy helpers, power-control queue operations, link-up/down notifications, and GPIO writes.

## Control Flow

The header defines the controller state model: `SCIC_INITIAL`, `SCIC_RESET`, `SCIC_INITIALIZING`, `SCIC_INITIALIZED`, `SCIC_STARTING`, `SCIC_READY`, `SCIC_RESETTING`, `SCIC_STOPPING`, and `SCIC_FAILED`. Implementations use this state machine to gate initialization, start, I/O submission, stop, reset, and failure handling.

Host start/stop coordination is represented through `IHOST_START_PENDING` and `IHOST_STOP_PENDING` bits plus `wait_for_start` and `wait_for_stop`. Device start/stop wait helpers use remote-device flag bits. The tag macros `ISCI_TAG`, `ISCI_TAG_SEQ`, and `ISCI_TAG_TCI` combine a sequence number with a task-context index so stale hardware completions can be rejected.

## Dependencies

This header depends on libsas/SAS ATA headers, ISCI remote-device, PHY, remote-node-table, register, unsolicited-frame, and firmware-parameter definitions. It also depends on Linux PCI, SCSI host, DMA, wait queue, tasklet, spinlock, and MMIO register access types through included headers.

Hardware-facing dependencies include SCI limits from `isci.h`, SCU remote-node counts, SMU/SCU register layouts, SGPIO register layout, cable-selection OEM fields, and silicon revision helpers.

## Integration Points

`struct isci_host` is embedded behind the libsas `sas_ha_struct` through `sas_ha.lldd_ha` and behind the SCSI host through `SHOST_TO_SAS_HA`. PCI integration is represented by `struct isci_pci_info`, `to_pci_info`, controller IDs, and `for_each_isci_host`.

The controller API is used by PHY, port, request, task, remote-device, and init code. It also exposes GPIO integration to libsas through `isci_gpio_write`, and cable-selection helpers used during host initialization and AFE setup.

## Risks

Many fields are shared between interrupt/tasklet paths, timers, libsas callbacks, and process-context lifecycle code. Correct use of `scic_lock`, wait queues, timer cancellation, and flag bits is required to avoid races during start, stop, suspend, resume, and device removal.

The tag format assumes `SCI_MAX_IO_REQUESTS` and `SCI_MAX_SEQ` remain powers of two and fit in the selected bit fields. Remote-node count selection differs for expander-attached SATA devices, so incorrect device typing can under-allocate hardware contexts.

Cable override and silicon-revision helpers directly influence analog front-end programming and link stability. Bad OEM data or override values can lead to hard-to-debug PHY training failures.

## Test and Build Signals

Build signals include successful compilation of all users of the prototypes, no incomplete-type issues around embedded arrays, and correct macro expansion for tags, GPIO count, and controller iteration.

Runtime validation should show clean controller start/stop waits, stable tag allocation/free behavior under load, correct remote-node allocation for SSP/STP devices, proper libsas host association, valid GPIO writes, and no timer or tasklet activity after deinit.
