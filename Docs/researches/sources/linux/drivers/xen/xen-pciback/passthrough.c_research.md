# Research: sources/linux/drivers/xen/xen-pciback/passthrough.c

## Purpose
This file implements the simple passthrough backend for Xen pciback. It tracks a list of real PCI devices assigned to a frontend and publishes the restricted PCI topology that the frontend should see.

## Important APIs and Data Structures
`struct passthrough_dev_data` stores a protected `dev_list` and mutex. The exported backend descriptor is `xen_pcibk_passthrough_backend`, providing init, free, find, publish, release, add, and get callbacks. Device entries are `struct pci_dev_entry` objects owned by pciback core structures.

## Control Flow
Backend init allocates and attaches the device-list container. Adding a device appends it to the list and calls the provided publish callback with domain, bus, devfn, and frontend device ID. Lookup scans the list for a matching domain/bus/devfn. Publishing roots emits only buses whose parent bridge is not also exported. Release removes entries and drops pcistub references, optionally under device lock. Free releases all devices, unlocks their pcistub ownership, and clears backend private data.

## Dependencies
The file depends on Linux PCI helpers, mutex/list APIs, pciback core types and callbacks from `pciback.h`, and pcistub reference management through `pcistub_put_pci_dev()`.

## Integration Points
Pciback core selects this backend through `xen_pcibk_passthrough_backend`. Xenbus publishing callbacks expose device and root-bus information to pcifront. PCI stub ownership provides the real device references that passthrough stores and later releases.

## Risks
All list access must hold the backend mutex. Publishing a device occurs after list insertion; if publish fails, callers must decide whether to release the entry. Root publishing must avoid exposing child buses when an ancestor bridge is already assigned. Release paths must lock devices when required and avoid dropping pcistub references twice.

## Test and Build Signals
Build requires pciback core and PCI support. Runtime signals include devices appearing in the frontend-visible topology, correct lookup by SBDF, root bus publication without duplicate parent/child roots, and clean pcistub reference release when devices or the backend are removed.
