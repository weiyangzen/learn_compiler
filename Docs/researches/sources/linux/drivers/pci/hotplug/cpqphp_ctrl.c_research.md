# Research: sources/linux/drivers/pci/hotplug/cpqphp_ctrl.c

## Purpose

This file implements the Compaq hotplug controller's event handling, slot insertion/removal state machines, resource-list allocation helpers, IRQ handler, pushbutton timer flow, and recursive PCI configuration logic for newly added boards and bridges.

## Important APIs/Data Structures

- Public entry points declared in `cpqphp.h`: `cpqhp_ctrl_intr()`, `cpqhp_event_start_thread()`, `cpqhp_event_stop_thread()`, `cpqhp_pushbutton_thread()`, `cpqhp_process_SI()`, `cpqhp_process_SS()`, `cpqhp_hardware_test()`, `cpqhp_slot_create()`, `cpqhp_slot_find()`, and `cpqhp_resource_sort_and_combine()`.
- `cpqhp_event_thread` is the worker thread awakened by hardware interrupts and pushbutton timers.
- `pushbutton_pending` bridges timer callbacks to the event thread.
- Resource helpers manipulate `struct pci_resource` linked lists, including sorting, combining, splitting, aligning, allocating, and returning resources.
- Board flows are centered on `board_added()`, `board_replaced()`, `remove_board()`, `configure_new_device()`, and `configure_new_function()`.

## Control Flow

The interrupt handler checks controller interrupt cause bits, wakes waiters for serial-output and reset-complete conditions, diffs `INT_INPUT_CLEAR` against `ctrl->ctrl_int_comp`, queues switch, presence, button, and power-fault events into the controller's 10-entry ring, clears hardware interrupt bits, and wakes the event thread.

The event thread sleeps until awakened. It either runs a pending pushbutton timer callback or drains each controller's event queue. Button release starts a 5-second blinking grace period; cancellation restores LEDs; timer expiration calls `cpqhp_process_SI()` for insertion or `cpqhp_process_SS()` for removal.

Insertion checks the interlock, distinguishes replacement from add, powers the slot for speed detection, optionally changes controller speed/mode, powers/configures the adapter, allocates resources, scans PCI devices into the kernel, and updates LEDs. Removal unconfigures kernel PCI devices, saves or returns resources, powers down the slot, and recreates an empty slot placeholder when hot-add is supported.

Recursive configuration programs bridges first, assigns bus/IO/memory/prefetch windows from resource lists, scans devices behind bridges, configures IRQ routing, and programs standard device BARs, latency/cache, ROM disable, and command bits.

## Dependencies

- Controller register helpers, structures, globals, and event constants from `cpqphp.h`.
- PCI config-space access, PCI hotplug core, kthreads, timers, wait queues, interrupts, and delays.
- PCI helper functions in `cpqphp_pci.c` for saving configs, validating replacement boards, configuring/unconfiguring kernel PCI devices, IRQ routing, and returning resources.

## Integration Points

- Called by hotplug slot ops in `cpqphp_core.c` for user-initiated enable/disable.
- Hardware IRQ path is registered by `cpqphp_core.c` via `request_irq()`.
- Uses `cpqhp_slot_list` as the cross-file inventory of present and empty slot functions.
- Coordinates with the PCI core through `cpqphp_pci.c` after hardware power and resource programming are complete.

## Risks

- Event queue capacity is fixed at 10 entries and overwrites by modulo index without explicit overflow protection.
- Resource allocation uses custom linked-list algorithms with many split/rollback paths; partial allocation failures can leak or double-return nodes if invariants are broken.
- Slot speed changes temporarily disable LEDs and slots for an entire segment, so incorrect detection can disrupt other adapters.
- `pushbutton_pending` is a single global pointer shared across controllers; simultaneous pushbutton timers can race or overwrite pending state.
- Long sleeps and hardware waits happen in worker context but still make hotplug behavior timing-sensitive.
- Several hardware error paths convert distinct failures to generic integer codes, making diagnosis difficult.

## Test/Build Signals

- Build signal: this file must link with `cpqphp_core.c` and `cpqphp_pci.c` for all declared public functions.
- Interrupt signal: toggling latch/presence/power-fault inputs should enqueue the expected `INT_*` event and wake `phpd_event`.
- Hot-add signal: a successful add should blink green, program resources, call PCI scan/add, then leave green LED on.
- Hot-remove signal: a successful remove should stop/remove PCI devices, power off the slot, return resources when applicable, and recreate an empty `pci_func`.
- Failure signal: amber LED on with green off, `WRONG_BUS_FREQUENCY`, `NOT_ENOUGH_RESOURCES`, or `DEVICE_TYPE_NOT_SUPPORTED` identify common rejection paths.
