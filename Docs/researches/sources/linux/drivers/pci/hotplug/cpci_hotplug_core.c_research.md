# Research: sources/linux/drivers/pci/hotplug/cpci_hotplug_core.c

## Purpose
`cpci_hotplug_core.c` implements the CompactPCI hotplug core. It registers CompactPCI slots with the PCI hotplug subsystem, manages a single hotplug controller, processes ENUM events by IRQ or polling thread, and coordinates insertion/extraction state transitions.

## Important APIs/Data Structures
The file owns `slot_list`, `list_rwsem`, slot count, global extraction counter, global controller pointer, worker thread pointer, and debug state. It defines `cpci_hotplug_slot_ops` for generic hotplug slot operations and exports `cpci_hp_register_bus()`, `cpci_hp_unregister_bus()`, `cpci_hp_register_controller()`, `cpci_hp_unregister_controller()`, `cpci_hp_start()`, `cpci_hp_stop()`, and `cpci_hotplug_init()`.

## Control Flow
A board driver registers a controller, then registers a PCI bus slot range. For each slot, the core allocates `struct slot`, fills bus/devfn/number, registers a `hotplug_slot`, and links it into `slot_list`. Starting initializes existing slots, optionally clears cold-insert INS bits, creates an IRQ-driven event thread or polling thread, and enables the controller IRQ if present.

The IRQ handler validates shared IRQ ownership, disables ENUM interrupts, and wakes the event thread. The event/poll thread calls `check_slots()`, which scans all slots for INS insertion bits, EXT extraction requests, or improper removal. Insertions call `cpci_configure_slot()`, set latch/adapter state, and turn the LED off. Extractions set latch open and extraction state, giving user space a chance to disable the slot. Manual disable unconfigures the slot, clears EXT, turns the LED on, and clears adapter/extraction state.

Stop disables IRQs and stops the worker thread. Unregistering the controller stops active work, frees IRQs, clears the controller, and unregisters all slots.

## Dependencies
The file depends on PCI hotplug core APIs, kthreads, IRQ APIs, rwsems, atomics, sleep/delay helpers, and CompactPCI CSR/PCI helpers implemented in `cpci_hotplug_pci.c`.

## Integration Points
Board-specific drivers such as `cpcihp_generic.c` register controllers and buses through this core. User-space hotplug operations enter through the registered `hotplug_slot_ops`. Low-level PCI configuration and CSR state changes are delegated to `cpci_hotplug_pci.c`.

## Risks
The design supports only one global controller. Polling and IRQ modes share global state and must stop the thread before unregistering resources. Extraction handling depends on user space responding while `extracting` remains set. Some functions return `-1` instead of standard errno values. Improper physical removal is detected only after config reads return `0xffff`.

## Test/Build Signals
Build signals include inclusion in `pci_hotplug-objs` when CompactPCI is enabled and exported symbols for board drivers. Runtime signals include registered slot names, active `cpci_hp_eventd` or `cpci_hp_polld`, successful insertion configuration, LED state changes, extraction notifications, and clean stop/unregister without live thread state.
