# Research: sources/linux/drivers/pci/hotplug/pciehp_core.c

## Purpose

This file registers the PCI Express Hot Plug port service driver and connects a PCIeHP controller to the generic PCI hotplug core. It builds hotplug slot operations, publishes slots to sysfs, performs initial/resume presence checks, and handles system and runtime power-management transitions.

## Important APIs/Data Structures

- Global module parameters `pciehp_poll_mode` and `pciehp_poll_time` control polling fallback behavior.
- `init_slot()` allocates `struct hotplug_slot_ops`, selects callbacks based on controller capabilities, initializes the PCI hotplug slot, and names it from the physical slot number.
- `cleanup_slot()` destroys the hotplug slot and frees the ops table.
- Sysfs callback helpers read or set attention, power, latch, and adapter status while runtime-resuming PCI config access.
- `pciehp_probe()` and `pciehp_remove()` are the PCIe port service lifecycle callbacks.
- `hpdriver_portdrv` is the `pcie_port_service_driver` registered by `pcie_hp_init()`.

## Control Flow

- Probe first verifies the service type and presence of a subordinate bus, creates a controller with `pcie_init()`, and stores it as port service data.
- It initializes the generic hotplug slot, initializes notifications through `pcie_init_notification()`, publishes the slot with `pci_hp_add()`, and then calls `pciehp_check_presence()` to synthesize a presence-change event if the current slot state and hardware state disagree.
- Removal reverses publication and notification setup, then releases controller resources.
- `pciehp_check_presence()` takes `reset_lock` and `state_lock`, reads presence/link state, and requests a presence-change event when an occupied off slot or empty on slot is detected.
- Sleep and runtime PM disable hotplug interrupts when PME is native, clear stale events on resume, mark command-completion state after config restore, detect device replacement during sleep, and run another presence check.

## Dependencies

- Uses shared PCIeHP declarations from `pciehp.h`.
- Calls controller hardware and notification helpers such as `pcie_init()`, `pcie_init_notification()`, `pcie_shutdown_notification()`, `pcie_clear_hotplug_events()`, `pcie_enable_interrupt()`, and `pcie_disable_interrupt()`.
- Calls PCIeHP control and PCI enumeration helpers such as `pciehp_request()`, `pciehp_card_present_or_link_active()`, `pciehp_device_replaced()`, `pciehp_reset_slot()`, and status/indicator helpers.
- Uses the generic PCI hotplug lifecycle APIs `pci_hp_initialize()`, `pci_hp_add()`, and `pci_hp_destroy()`.
- Integrates with PCIe port service registration through `pcie_port_service_register()`.

## Integration Points

- This is the binding layer between PCIe port services and the hotplug sysfs ABI.
- The ops selected in `init_slot()` determine which generic sysfs attributes appear for a PCIeHP slot.
- PM callbacks coordinate with controller IRQ handling and the state machine in `pciehp_ctrl.c`.
- Replacement detection during resume marks old subordinate devices disconnected before queueing a synthetic presence-change event.

## Risks

- Probe has several staged setup steps; each failure path must unwind notification, slot, and controller resources in the right order.
- PM paths assume native PME ownership before disabling or enabling hotplug interrupts. Incorrect ownership detection could leave events unhandled or double-managed.
- Resume paths intentionally synthesize events because Slot Status can be stale; skipping the explicit presence check can miss inserted or removed cards.
- Slot ops are dynamically allocated and stored in the embedded hotplug slot. Cleanup must not run before sysfs callbacks are quiesced.

## Test/Build Signals

- Build signal: `pcie_hp_init()` must link with PCIe port service infrastructure and other PCIeHP translation units.
- Probe signal: a hotplug-capable PCIe port with a subordinate bus should register a numbered slot and publish sysfs attributes.
- PM signal: suspend/runtime suspend should disable interrupts when appropriate, and resume should re-enable interrupts plus rescan presence.
- Error signal: missing subordinate bus, controller init failure, notification setup failure, or hotplug publication failure should abort probe and clean up.
