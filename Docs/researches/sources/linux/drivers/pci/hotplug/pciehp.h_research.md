# Research: sources/linux/drivers/pci/hotplug/pciehp.h

## Purpose

This header defines the shared state, constants, logging helpers, and internal function contracts for the PCI Express Hot Plug driver. It ties together the PCIeHP core, controller state machine, hardware register access layer, PCI enumeration layer, and sysfs hotplug operations.

## Important APIs/Data Structures

- `struct controller` is the central PCIeHP object and represents both a hotplug controller and its single slot.
- Controller fields cache PCIe slot capabilities/control state, command-completion synchronization, pending events, notification state, power-fault state, polling thread, slot state, button delayed work, hotplug core object, reset lock, and sysfs request completion state.
- Slot state constants are `OFF_STATE`, `BLINKINGON_STATE`, `BLINKINGOFF_STATE`, `POWERON_STATE`, `POWEROFF_STATE`, and `ON_STATE`.
- Synthetic action flags `DISABLE_SLOT` and `RERUN_ISR` share `pending_events` with hardware Slot Status bits while staying above the 16-bit status width.
- Capability macros such as `ATTN_BUTTN()`, `POWER_CTRL()`, `MRL_SENS()`, `ATTN_LED()`, `PWR_LED()`, `NO_CMD_CMPL()`, and `PSN()` decode cached slot capabilities.
- Inline helpers `slot_name()` and `to_ctrl()` bridge generic hotplug slots back to PCIeHP controllers.

## Control Flow

- Hardware/IRQ code records events in `controller->pending_events`; controller logic in `pciehp_ctrl.c` consumes those events and transitions `controller->state`.
- Sysfs hotplug operations use `pciehp_sysfs_enable_slot()` and `pciehp_sysfs_disable_slot()` to enqueue requests and wait on `requester` for the IRQ thread to finish.
- Hardware control functions declared here power slots, set indicators, read latch/presence/link state, clear events, enable/disable interrupts, and release controller resources.
- PCI enumeration helpers declared here configure and unconfigure devices below the hotplug port.
- Reset and power-management paths use `reset_lock`, `depth`, and replacement detection to protect link/presence reads across slot reset and sleep transitions.

## Dependencies

- Includes kernel types, PCI, PCI hotplug, delay, mutex, rwsem, and workqueue headers.
- Includes PCIe port service declarations from `../pcie/portdrv.h`.
- Depends on PCI Express config constants such as `PCI_EXP_SLTCAP_*`, `PCI_EXP_SLTSTA_*`, and slot-control indicator values.
- Exposes globals `pciehp_poll_mode` and `pciehp_poll_time`, which are defined and configured in `pciehp_core.c`.

## Integration Points

- `pciehp_core.c` allocates/initializes the controller, registers the hotplug slot, and hooks the PCIe port service driver.
- `pciehp_ctrl.c` implements the state machine declarations for presence/link changes, button presses, and sysfs enable/disable.
- Hardware-specific PCIeHP code uses the register access declarations to manage slot power, indicators, command-completion waits, and IRQ/poll notifications.
- The generic PCI hotplug core uses `controller.hotplug_slot` and callback declarations to expose the slot to user space.

## Risks

- `struct controller` contains multiple synchronization domains. Misusing `ctrl_lock`, `state_lock`, `reset_lock`, `queue`, or `requester` can deadlock or race hardware access.
- `pending_events` mixes hardware Slot Status bits with synthetic flags, so new synthetic flags must remain outside the hardware bit range.
- State constants are plain integers; callers must consistently hold `state_lock` when inspecting or mutating state.
- The 1:1 controller-to-slot assumption is embedded in the structure and helper APIs, unlike older hotplug drivers that model controllers and slots separately.

## Test/Build Signals

- Build signal: all PCIeHP translation units must agree on `struct controller` layout and function prototypes declared here.
- State-machine signal: transitions should only use the defined state constants and should wake `requester` after pending sysfs requests complete.
- Hardware signal: capability macros should correctly reflect the Slot Capabilities register cached during controller initialization.
- PM/reset signal: code touching link or presence during reset should use the declared `reset_lock` contract.
