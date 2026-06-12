# Research: sources/linux/include/linux/device/bus.h

## Purpose
`device/bus.h` declares the bus-specific portion of the Linux driver model: `struct bus_type`, bus registration, bus attributes, device/driver iteration, matching helpers, and bus notifier events.

## Important APIs/data structures
`struct bus_type` names a bus and defines default attribute groups, match/uevent/probe/sync_state/remove/shutdown callbacks, IRQ affinity, online/offline, legacy suspend/resume, virtual-function count, DMA configure/cleanup, PM operations, driver-override support, and parent-lock requirements.

Other important definitions include `struct bus_attribute`, `device_match_t`, `device_iter_t`, generic match helpers, bus device/driver iteration APIs, ACPI/OF/fwnode/devt/name lookup wrappers, breadth-first sorting, notifier registration, `enum bus_notifier_event`, and root kset/device accessors.

## Control flow
A subsystem registers a `bus_type`. Device and driver registration against that bus triggers matching and probing through bus callbacks. Code can rescan devices, iterate devices or drivers, find devices by generic criteria, create bus attributes, and receive notifier callbacks around add/remove/bind/unbind events.

## Dependencies
It depends on kobject, klist, PM types, device and driver forward declarations, firmware-node and ACPI/OF types, notifier blocks, and CPU masks through callback signatures.

## Integration points
It integrates buses such as PCI, platform, USB-like subsystems, and virtual buses with the driver core. `device.h`, `class.h`, and `driver.h` reuse its match and iterator typedefs.

## Risks
Match callbacks may run with or without the device lock held, so bus implementations must be lock-aware. Notifiers are likely called with the device lock held, making reentrant driver-core operations risky. Parent-lock and driver-override flags change core behavior and must match bus semantics.

## Test/build signals
Build signal is bus implementations compiling against callback signatures. Runtime signals include bus registration, device-driver matching, deferred probe behavior, bus rescans, notifier ordering, sysfs bus attributes, and device lookup helpers returning referenced devices.
