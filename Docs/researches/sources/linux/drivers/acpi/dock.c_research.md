# Research: sources/linux/drivers/acpi/dock.c

## Purpose
Implements ACPI dock-station and bay handling, tracking dock objects and dependent devices, translating ACPI dock/undock notifications into hotplug operations, and exposing dock control/status in sysfs.

## Important APIs/Data Structures
- `struct dock_station`: tracks the dock ACPI handle, flags, last dock time, dependent device list, and the synthetic platform device representing the dock.
- `struct dock_dependent_device`: links dependent ACPI devices to a dock station.
- Registration helpers: `register_dock_dependent_device()`, `is_dock_device()`, `acpi_dock_add()`.
- Event helpers: `dock_present()`, `hotplug_dock_devices()`, `hot_remove_dock_devices()`, `dock_event()`, `handle_dock()`, `handle_eject_request()`, `dock_notify()`.
- Sysfs attributes on the synthetic dock device: `docked`, `flags`, `undock`, `uid`, `type`.

## Control Flow
`acpi_dock_add()` is the creation path. It builds a platform device named `dock`, stores a `dock_station` inside its platform data, marks its type flags based on ACPI matching helpers, creates the sysfs group, adds the dock object itself as a dependent device, and links it into the global dock list.

Dependent devices can later register themselves with `register_dock_dependent_device()`. On dock events, `dock_notify()` resolves the station and normalizes event semantics: for true dock stations a `DEVICE_CHECK` with `_DCK` present is treated as an eject request. For add/dock-like events, if the device is not already enumerated and no recent dock is in progress, the code runs `_DCK(1)`, verifies presence, performs dependent-device fixups and handler calls, scans any newly present dependents, completes docking, emits uevents, takes the ACPI lock, and updates GPEs.

Undock handling runs through `handle_eject_request()`. It emits the undock uevent first while the synthetic device still exists, hot-removes dependent devices in reverse order, executes `_DCK(0)`, unlocks/ejects the ACPI object, verifies disappearance, and clears the undocking flag. Depending on `immediate_undock`, ATA-bay semantics, or surprise removal, `dock_notify()` either performs the eject immediately or only notifies userspace and waits for an explicit write to the `undock` sysfs file.

## Dependencies
- ACPI hotplug and scan helpers from `internal.h`, including `acpi_bus_scan()`, `acpi_bus_trim()`, and hotplug callback registration state on devices.
- Platform-device core for the synthetic dock device.
- Sysfs/kobject uevents for dock/undock signaling.
- ACPI methods `_STA`, `_DCK`, `_LCK`, `_EJ0`, `_UID` and ACPI matching helpers for dock/ATA/battery bays.

## Integration Points
- Provides shared dock logic for other ACPI scan/driver code that marks devices as dock dependents.
- Exposes user-facing control via the synthetic `dock` platform device and its sysfs files.
- Invokes driver-specific hotplug callbacks (`fixup`, `notify`, `uevent`) stored in each dependent ACPI device’s hotplug context.
- Ties ACPI dock semantics into the general ACPI namespace scan and trim paths.

## Risks
- Dock/undock timing is race-prone; the `dock_in_progress()` heuristic and one-second cooldown explicitly guard against spurious repeated events.
- Surprise-removal and deferred-undock paths differ, so dependent drivers must tolerate both immediate and userspace-mediated removal semantics.
- The code assumes synthetic dock-device lifetime stays valid while uevents and dependent callbacks run; ordering mistakes here would be disruptive.
- Reverse-order removal hints at inter-device dependencies; changes to ordering could break complex bay/dock topologies.

## Test/Build Signals
- Built with ACPI dock support and activated when dock-like ACPI objects are discovered.
- Runtime evidence includes synthetic `dock` platform devices, dock sysfs attributes, emitted `EVENT=dock`/`EVENT=undock` uevents, and hotplug behavior of dependent devices.
- Kernel logs flag docking/undocking attempts and failures such as inability to dock or undock.
