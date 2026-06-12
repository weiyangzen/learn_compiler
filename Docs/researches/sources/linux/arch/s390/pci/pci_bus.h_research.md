# Research: sources/linux/arch/s390/pci/pci_bus.h

## Purpose
Declares the public bus-management interface for the s390 zPCI subsystem and provides the safe
iteration macro for registered zPCI buses.

## Important APIs/Data Structures
Important declarations include `zpci_bus_device_register()`, `zpci_bus_device_unregister()`,
`zpci_bus_scan_bus()`, `zpci_bus_scan_device()`, `zpci_bus_remove_device()`, `zpci_alloc_domain()`,
`zpci_setup_bus_resources()`, and `zdev_from_bus()`. The `zpci_bus_for_each()` macro wraps refcount-
safe iteration over `struct zpci_bus` instances.

## Control Flow
Control flow is declarative rather than executable: callers acquire buses through the exported APIs,
and the iterator macro repeatedly calls `zpci_bus_get_next()` until the list is exhausted. The
inline helpers only perform `kref_get()` and `devfn` to `zdev` translation.

## Dependencies
Depends on `linux/pci.h` types plus the zPCI structures declared elsewhere in the architecture PCI
stack. The header assumes callers understand the `struct zpci_bus` and `struct zpci_dev` ownership
rules implemented in `pci_bus.c`.

## Integration Points
This header is the contract shared by CLP discovery, event handling, sysfs/recovery code, and device
scan/remove paths. It is also the place where generic PCI buses are mapped back into zPCI function
objects through `zdev_from_bus()`.

## Risks
The primary risk is misuse of the iteration and refcounting contract: consumers must let the macro
own the cursor lifecycle instead of caching stale pointers. Another risk is treating
`zdev_from_bus()` as a general lookup without checking `devfn` bounds or bus provenance.

## Test/Build Signals
Build signals are straightforward: the header must compile cleanly wherever zPCI internals are used.
There are no tests here; validation is indirect through all s390 PCI compilation units that include
it.
