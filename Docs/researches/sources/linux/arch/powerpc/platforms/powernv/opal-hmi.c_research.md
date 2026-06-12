# Research: sources/linux/arch/powerpc/platforms/powernv/opal-hmi.c

## Purpose
This file handles OPAL-delivered Hypervisor Maintenance Interrupt (HMI) events on PowerNV. It decodes event details, defers printing and policy decisions to workqueue context, and forces a platform error reboot for unrecoverable HMI conditions.

## Important APIs/Data Structures
- `struct OpalHmiEvtNode`: queued copy of one HMI event.
- `struct xstop_reason`: maps checkstop reason bits to human-readable unit/description strings.
- Print/decoder helpers:
  - `print_core_checkstop_reason()`
  - `print_nx_checkstop_reason()`
  - `print_npu_checkstop_reason()`
  - `print_checkstop_reason()`
  - `print_hmi_event_info()`
- Event plumbing:
  - notifier `opal_hmi_handler_nb`
  - `opal_handle_hmi_event()`
  - work item `hmi_event_work`
  - worker `hmi_event_handler()`
- Initializer `opal_hmi_handler_init()`.

## Control Flow
- `opal_hmi_handler_init()` registers a notifier for `OPAL_MSG_HMI_EVT` once.
- `opal_handle_hmi_event()` runs in notifier context:
  - Filters non-HMI messages.
  - Allocates a copy of the event with `GFP_ATOMIC`.
  - Queues it on `opal_hmi_evt_list`.
  - Schedules `hmi_event_work`.
- `hmi_event_handler()` drains the queue in process context:
  - Prints each event with severity-appropriate formatting.
  - Tracks whether any disposition is not recovered.
  - After draining the queued copy list, if any unrecoverable event was seen, drains any remaining OPAL message queue entries for more HMI events and then calls `pnv_platform_error_reboot()`.
- `print_hmi_event_info()` interprets severity, disposition, HMER/TFMR contents, and on newer event versions decodes malfunction-alert reasons down to core/NX/NPU-specific bit meanings.

## Dependencies
- OPAL message notifier infrastructure and HMI event structure definitions.
- Linux workqueue, list, spinlock, and rate-limiting support.
- PowerNV platform reboot/error handling through `pnv_platform_error_reboot()`.
- CPU table/version support only indirectly through included headers; the file mostly interprets firmware event payloads.

## Integration Points
- Consumes OPAL asynchronous HMI events.
- Defers heavy logging and reboot decisions out of interrupt/notifier context into a workqueue.
- Escalates unrecoverable platform faults into the broader PowerNV error-reboot path.

## Risks
- HMI events may indicate severe hardware failure; the code intentionally prioritizes printing and crash-safe escalation over graceful continuation.
- Some decode paths depend on firmware and hardware generation providing meaningful reason bits; missing reasons are tolerated but reduce diagnosis quality.
- Allocation failure in notifier context drops the event and logs an error, which can lose diagnostic detail during a critical hardware failure.

## Test/Build Signals
- Built unconditionally in the base PowerNV object list.
- Initialization success is tied to successful notifier registration.
- Runtime signals are printed HMI diagnostic lines and platform reboot on unrecoverable HMI events.
