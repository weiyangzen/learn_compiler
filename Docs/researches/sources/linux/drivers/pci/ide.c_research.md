# Research: sources/linux/drivers/pci/ide.c

## Purpose
This file implements PCIe Integrity and Data Encryption support for selective IDE streams. It discovers IDE capability blocks, allocates stream resources, registers streams in sysfs, programs requester ID and address associations, enables/disables streams, and exposes host-bridge stream availability.

## Important APIs and Data Structures
Key exported APIs include `pci_ide_init()`, `pci_ide_stream_alloc()`, `pci_ide_stream_free()`, `pci_ide_stream_release()`, `pci_ide_stream_register()`, `pci_ide_stream_unregister()`, `pci_ide_to_settings()`, `pci_ide_stream_setup()`, `pci_ide_stream_teardown()`, `pci_ide_stream_enable()`, `pci_ide_stream_disable()`, `pci_ide_init_host_bridge()`, `pci_ide_set_nr_streams()`, and `pci_ide_destroy()`. Important data structures include `struct pci_ide`, `struct pci_ide_partner`, `struct pci_ide_regs`, local `struct stream_index`, and host/device IDA pools.

## Control Flow
`pci_ide_init()` initializes the per-device stream IDA, checks PCIe IDE capability, validates endpoint/root-port pairing, records capability limits, claims already-active stream IDs, and reserves inactive streams with the reserved stream ID. Allocation reserves a host-bridge stream, root-port selective stream, and endpoint selective stream, computes requester ID and memory association ranges, and fills a `pci_ide` descriptor. Registration reserves a stream ID and creates a host-bridge sysfs link. Setup writes RID/address association registers and initial control state. Enable sets the stream enable bit and checks for secure state; release unwinds enable, setup, registration, and allocation in reverse order.

## Dependencies
The file depends on PCIe extended capability access, `linux/pci-ide.h`, bitfield helpers, IDA allocation, sysfs links, host bridge data, PCI bridge resources, SR-IOV VF ID helpers, and PCI resource-to-bus conversions.

## Integration Points
PCI device discovery calls `pci_ide_init()` and cleanup calls `pci_ide_destroy()`. Endpoint or security-capable drivers can allocate and program streams through the exported APIs. Host-bridge sysfs exposes `available_secure_streams` through `pci_ide_attr_group`.

## Risks
Stream resource allocation spans host bridge, root port, and endpoint and must be unwound exactly. The capability parser rejects variable selective-stream address association counts by truncating further streams. Enable success only proves secure state at that moment; later insecurity must be handled asynchronously elsewhere. SR-IOV requester ID range calculation must cover enabled VFs correctly.

## Test and Build Signals
Build coverage requires PCI IDE definitions. Runtime signals include correct `available_secure_streams`, successful stream sysfs link creation, expected register programming on both endpoint and root port, secure-state transition after enable, and clean resource release with no leaked IDA allocations.
