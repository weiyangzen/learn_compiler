# Research: sources/linux/drivers/pci/hotplug/shpchp_ctrl.c

## Purpose
This file implements the SHPC hotplug policy engine. It translates controller events and sysfs requests into slot state transitions, power and LED commands, bus speed changes, and PCI device add/remove operations.

## Important APIs and Data Structures
Important entry points include `shpchp_handle_attention_button()`, `shpchp_handle_switch_change()`, `shpchp_handle_presence_change()`, `shpchp_handle_power_fault()`, `shpchp_sysfs_enable_slot()`, `shpchp_sysfs_disable_slot()`, and `shpchp_queue_pushbutton_work()`. The file uses `struct event_info` and local `struct pushbutton_work_info` for deferred work.

## Control Flow
Hardware interrupt helpers identify the affected slot, update saved status, create an event, and queue work. `interrupt_event_handler()` handles button presses, power faults, and generic status refresh. Button flow uses a five-second blink/cancel window before queueing actual power-on or power-off work. Enable checks adapter presence, latch closed, and power off, applies AMD POGO erratum handling if required, powers the slot, selects a compatible bus speed, enables the slot, waits, checks power faults, enumerates PCI devices, and turns the green LED on. Disable validates presence, latch, and power, removes devices, disables the slot, and updates LEDs/state.

## Dependencies
It depends on SHPC hardware commands from `shpchp_hpc.c`, PCI enumeration helpers from `shpchp_pci.c`, PCI bus speed metadata, per-slot workqueues, and the shared structures in `shpchp.h`.

## Integration Points
`shpchp_hpc.c` calls the event handlers from the ISR. `shpchp_core.c` calls the sysfs enable/disable wrappers through hotplug operations. PCI devices are added and removed via `shpchp_configure_device()` and `shpchp_unconfigure_device()`.

## Risks
The slot state machine must handle simultaneous button, sysfs, and interrupt events without double enabling or disabling. Bus speed changes are unsafe when other devices occupy the bus, so the code checks for existing devices. Power fault handling and the AMD POGO erratum path are hardware-sensitive.

## Test and Build Signals
Runtime tests should cover sysfs enable/disable, attention-button delayed actions and cancellation, latch-open rejection, presence changes, power faults, bus speed mismatch errors, and device enumeration/removal under the global PCI lock.
