# Research: sources/linux/tools/power/cpupower/utils/helpers/pci.c

## Purpose
This x86-only helper wraps libpci initialization and device lookup for cpupower code that needs PCI configuration-space access, mainly AMD legacy power/boost monitoring.

## Important APIs/Data Structures
Public APIs are `pci_acc_init` and `pci_slot_func_init`. They return `struct pci_dev *` and fill a caller-owned `struct pci_access **` that must be cleaned up with `pci_cleanup` when a device is returned.

## Control Flow
`pci_acc_init` allocates a libpci access object, initializes a filter from the supplied domain/bus/slot/function/vendor/device selectors, scans the bus, returns the first matching device, or cleans up and returns null when no match is found. `pci_slot_func_init` specializes this to domain 0, bus 0, caller-selected slot/function, and wildcard vendor/device.

## Dependencies
It is compiled only on i386/x86_64 and depends on libpci (`pci_alloc`, `pci_filter_init`, `pci_init`, `pci_scan_bus`, `pci_filter_match`, `pci_cleanup`).

## Integration Points
`helpers/amd.c` uses `pci_slot_func_init` to read AMD boost state registers. `idle_monitor/amd_fam14h_idle.c` uses it to access AMD family 12h/14h package C-state counters.

## Risks
Only the first matching PCI device is returned. On no match, cleanup happens internally; on success, cleanup is the caller's responsibility. Hardcoded domain/bus assumptions in `pci_slot_func_init` fit the current AMD use cases but are not a general topology search.

## Test/Build Signals
Build requires libpci headers and library on x86. Runtime tests should cover successful lookup of AMD northbridge functions, no-device failure, and cleanup in both helper users.
