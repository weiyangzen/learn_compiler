# Research: sources/linux/drivers/soc/xilinx/xlnx_event_manager.c

## Purpose
Implements the Xilinx firmware event manager, allowing client drivers to register callbacks for firmware notification events and suspend-init callbacks, then dispatching those callbacks from a firmware-triggered SGI interrupt.

## Important APIs/Data Structures
Exported APIs are `xlnx_register_event` and `xlnx_unregister_event`. Main data structures are `struct registered_event_data`, `struct agent_cb`, the `reg_driver_map` hashtable keyed by node/event or callback type, `virq_sgi`, `sgi_num`, and `event_manager_availability`.

## Control Flow
Probe checks firmware support/version for `PM_REGISTER_NOTIFIER`, maps and requests per-CPU SGI 15 by default, installs CPU hotplug callbacks to enable/disable the SGI, registers the SGI with firmware, and marks the manager available. Registration validates callback type and function, stores callbacks in the hashtable, splits error-event masks into one bit per registered key when needed, and calls `zynqmp_pm_register_notifier`. SGI handling fetches callback payload from firmware, dispatches suspend or notify callbacks, and re-registers notify events to receive future notifications.

## Dependencies
Depends on Xilinx ZynqMP firmware APIs, firmware event-manager headers, IRQ domains, per-CPU IRQs, CPU hotplug state, SGI support from the interrupt parent, kernel hashtables/lists, and module parameter support for `sgi_num`.

## Integration Points
Client drivers register for PM notify or suspend callbacks through the exported APIs. Firmware sends events through registered SGIs and callback data queried via `GET_CALLBACK_DATA`. The Kconfig option `XLNX_EVENT_MANAGER` enables this driver when firmware support exists.

## Risks
The global hashtable is not protected by an explicit lock, so concurrent register/unregister and interrupt dispatch require external serialization assumptions. Error-event masks are expanded into individual bits, making rollback paths important. `cpuhp_remove_state(CPUHP_AP_ONLINE_DYN)` does not store the dynamic state ID returned by setup, which may be fragile. Firmware version and SGI registration failures leave the exported API returning availability errors.

## Test/Build Signals
Build with `CONFIG_XLNX_EVENT_MANAGER` and `CONFIG_ZYNQMP_FIRMWARE`. Runtime signals include successful firmware feature version check, `SGI %d Registered over TF-A` log, callbacks invoked with expected payloads, unregister removing firmware notifiers when callback lists become empty, and clean cleanup of per-CPU IRQs and hashtable entries on remove.
