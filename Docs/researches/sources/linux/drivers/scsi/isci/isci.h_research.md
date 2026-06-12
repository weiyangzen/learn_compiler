# Research: sources/linux/drivers/scsi/isci/isci.h

## Purpose

`isci.h` is the shared base header for the Intel C600 SAS controller driver. It defines driver name, hardware resource sizes, controller limits, completion/unsolicited-frame sizing, generic SCI status values, I/O and task status aliases, byte-order helpers, interrupt entry prototypes, timer wrappers, and the reusable state-machine abstraction used by host and PHY code.

## Important APIs and Data Structures

Important constants include `DRV_NAME`, PCI BAR indices and sizes, MSI-X counts, queue depth, stop timeout, invalid I/O tag value, PHY/port/device/request limits, completion queue sizing, unsolicited-frame sizing, and maximum SCU transfer sizes. `check_sizes()` uses `BUILD_BUG_ON*` checks to enforce power-of-two and range assumptions.

`enum sci_status` is the broad return-code vocabulary for controller, PHY, port, remote-device, I/O, and task-management operations. `enum sci_io_status` and `enum sci_task_status` map I/O and task results onto that same status namespace.

`sci_swab32_cpy()` converts frame data between standard SCSI/SAS layouts and SCU hardware dword-swapped order. `struct sci_timer` wraps `struct timer_list` with a cancellation flag. `struct sci_base_state_machine`, `sci_state_transition_t`, and `struct sci_base_state` define the small state-machine framework implemented in `host.c`.

## Control Flow

This file provides the common control-flow vocabulary rather than concrete flow. Callers initialize state machines with `sci_init_sm`, then transition with `sci_change_state`; state tables provide optional enter and exit callbacks. Timed flows use `sci_init_timer`, `sci_mod_timer`, and `sci_del_timer`, with timer callbacks checking the `cancel` flag when synchronous deletion is not possible under the controller lock.

SCI status values gate most driver transitions. Host, PHY, remote-device, and request code return `SCI_SUCCESS`, state/resource failures, protocol failures, timeout, retry, and reset-specific statuses to decide whether to post hardware requests, retry, complete to libsas, or move a state machine to failure.

## Dependencies

The header depends on Linux interrupt, type, timer, jiffies, byte-swap, and compile-time assertion facilities. It exports ISR prototypes implemented by host code and uses `cable_selection_override`, which is defined by module initialization code.

Hardware dependencies are encoded as queue and resource limits: completion queues combine critical notifications, events, unsolicited frames, I/O requests, and scratch entries; unsolicited frame buffers are fixed at 1024 bytes; maximum I/O request and sequence counts are assumed power-of-two for tag handling.

## Integration Points

Every ISCI component includes this header directly or indirectly. `host.c` implements the state-machine functions and ISRs declared here, `phy.c` uses `sci_timer` and `sci_swab32_cpy`, request/task paths use SCI status aliases, and init code defines the cable-selection module parameter.

The interrupt prototypes are passed to PCI IRQ setup. The timer abstraction is shared by controller, PHY, power-control, and port-agent timers, giving the driver a consistent cancellation convention.

## Risks

The generic status namespace is large and shared across subsystems; incorrect mapping from a lower-level status to an I/O or task result can produce wrong libsas/SCSI error behavior. Several comments note partial-success cases where higher layers must continue recovery carefully.

The timer cancellation design relies on callbacks checking `tmr->cancel`. Paths that call `timer_delete()` without checking in the callback, or that reuse a timer without resetting the flag through `sci_mod_timer`, can race with deinit.

Changing any resource-limit macro affects DMA allocation sizes, queue pointer masks, tag layout, and compile-time assertions. Such changes require coordinated updates across host, request, unsolicited-frame, and register programming code.

## Test and Build Signals

Build signals include successful `BUILD_BUG_ON*` checks, valid declarations for timer and state-machine users, and no enum/prototype mismatches across ISCI objects.

Runtime signals include correct ISR registration, no timer callbacks acting after cancellation, successful dword-swapped SAS/SATA frame parsing, and stable behavior at queue-limit boundaries such as maximum I/O requests, unsolicited frames, and completion entries.
