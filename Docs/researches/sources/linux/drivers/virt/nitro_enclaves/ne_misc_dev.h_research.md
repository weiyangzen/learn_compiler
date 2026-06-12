# Research: sources/linux/drivers/virt/nitro_enclaves/ne_misc_dev.h

## Purpose
Defines shared Nitro Enclaves misc-device data structures used to track enclave resources and global device references.

## Important APIs/Data Structures
`struct ne_mem_region` tracks a user memory region, pages, size, and userspace address. `struct ne_enclave` tracks per-enclave state including mutex, event queue, memory list, CPU masks, slot UID, NUMA node, vCPU count, and state. `enum ne_state` defines `INIT`, `RUNNING`, and `STOPPED`. `struct ne_devs` stores pointers to the miscdevice and PCI device.

## Control Flow
This header has no executable flow, but its structures drive the misc ioctl state machine and PCI event scanning.

## Dependencies
Includes Linux cpumask, list, miscdevice, mm, mutex, PCI, waitqueue headers, and `ne_pci_dev.h`.

## Integration Points
`ne_misc_dev.c` owns most `struct ne_enclave` mutation. `ne_pci_dev.c` uses enclave list entries and event queue fields when propagating out-of-band events. `ne_devs` links the misc and PCI halves.

## Risks
The header couples PCI and misc components tightly. CPU masks and page arrays require disciplined cleanup in every allocation and release path. `mm` ownership is used to reject ioctl operations from a different process address space.

## Test/Build Signals
Build coverage comes through the composite Nitro module. Tests should exercise allocation/free of every field represented here through create, add resources, start, event, and release flows.
