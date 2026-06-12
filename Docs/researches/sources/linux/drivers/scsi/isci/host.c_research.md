# Research: sources/linux/drivers/scsi/isci/host.c

## Purpose

`host.c` implements the ISCI controller core: generic state-machine helpers, interrupt and completion dispatch, controller start/stop/reset, DMA memory registration, hardware initialization, PHY startup sequencing, power spin-up control, AFE/cable programming, tag and remote-node allocation, I/O posting/completion gates, unsolicited-frame release, and SGPIO writes.

## Important APIs and Data Structures

The file implements `sci_init_sm` and `sci_change_state` for all ISCI state machines. Public host APIs include `isci_host_init`, `isci_host_start`, `isci_host_scan_finished`, `isci_host_deinit`, `isci_msix_isr`, `isci_intx_isr`, `isci_error_isr`, `isci_host_completion_routine`, controller I/O/task functions, RNC allocation/free, tag allocation/free, link-up/link-down callbacks, frame release/copy helpers, and `isci_gpio_write`.

Key state lives in `struct isci_host`: completion queue pointers, SMU/SCU registers, task contexts, remote node contexts, unsolicited-frame control, request table, power-control queue, PHY/port arrays, controller state machine, timers, and TCI pool. The controller state table drives transitions among reset, initialized, starting, ready, stopping, resetting, and failed states.

## Control Flow

Interrupt flow starts in MSI-X or INTx handlers. Normal completions schedule the host tasklet; error interrupts enter `sci_controller_error_handler`. The tasklet locks the controller, drains completion queue entries, clears interrupts, unmasks hardware, and updates interrupt coalescing based on active TCI count.

Completion processing decodes each hardware entry as task, SDMA, unsolicited frame, event, or notify. Task completions validate the request tag sequence before calling request completion. Unsolicited frames are routed to PHY or remote-device handlers based on frame type and remote-node index. Events are routed to request, remote-device, or PHY handlers depending on SCU event type.

Initialization constructs the controller, resets hardware, initializes AFE, discovers hardware capacities, initializes PHY and port register pointers, initializes port configuration, allocates coherent DMA memory, writes DMA base registers, constructs unsolicited-frame control, and enables SGPIO. Start builds TCI and RNI free pools, initializes completion and unsolicited-frame queues, starts ports, starts PHYs one at a time with timers, enables interrupts, and transitions to ready when configured PHYs finish or timeout occurs.

Stop/deinit transitions from ready to stopping, stops remote devices and ports, waits for stop completion, stops PHYs, disables SGPIO, resets the controller, and synchronously deletes controller, port, PHY, port-agent, and power-control timers.

## Dependencies

This file depends on register definitions, SCU completion and event code helpers, port, PHY, remote-device, request, remote-node-table, unsolicited-frame-control, task-context, remote-node-context, probe-ROM/OEM definitions, Linux circular-buffer helpers, tasklets, spinlocks, timers, coherent DMA, MMIO accessors, and libsas GPIO helpers.

Hardware dependencies include SMU completion queue format, interrupt status/mask behavior, SCU unsolicited-frame queue registers, task-context assignment registers, port task scheduler, AFE revision-specific programming, SGPIO registers, and post-context command semantics.

## Integration Points

`init.c` calls host allocation, initialization, start, deinit, and interrupt handlers. `phy.c` calls link-up/down and power-control APIs. Request/task paths call controller start, continue, terminate, complete, and task posting APIs. Remote-device code uses RNC allocation/free and stop notifications. Libsas reaches GPIO support through `isci_gpio_write`.

The host also integrates with SCSI scan progress through `isci_host_scan_finished`, which waits for controller start completion and drains libsas work before declaring scan completion.

## Risks

Completion queue handling depends on cycle-bit and pointer arithmetic; off-by-one errors can lose completions or reread stale entries. Request completion validates tag sequence numbers, but any missed active-flag or sequence update can cause stale hardware completions to affect reused requests.

Several paths run under `scic_lock`, including interrupt, tasklet, timer, start/stop, and PHY callbacks. Timer cancellation uses the shared `sci_timer.cancel` convention, so deinit and state exits must cancel every relevant timer.

AFE initialization programs many revision- and cable-dependent magic values. Incorrect silicon revision detection, cable overrides, or OEM AFE values can break link training. Power-control queueing also has special wide-port SAS behavior where phys with matching SAS addresses are granted together.

Stop and error handling include TODOs and partial behavior: SDMA completion errors mostly log, stopping-state `sci_controller_complete_io` is unimplemented, and fatal controller events move to failed state without full recovery in this file.

## Test and Build Signals

Build signals include successful linkage with all ISCI companion objects, valid register field macros, coherent DMA allocation types, tasklet callback prototype, timer callbacks, and GPIO helpers.

Runtime validation should cover PCI probe initialization, controller reset/initialize/start to ready, MSI-X and INTx completion handling, link-up/link-down routing, request tag allocation under load, stale completion rejection, RNC allocation for SSP/STP devices, unsolicited frame routing and release, stop/deinit with no timer leaks, suspend/resume reinitialization, SGPIO writes, and behavior after controller timeout or error interrupts.
