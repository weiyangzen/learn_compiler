# Research: sources/linux/include/linux/pci-ide.h

## Purpose
Declares common helpers and data structures for PCIe Integrity and Data Encryption key-management stream setup.

## Important APIs/Data Structures
`enum pci_ide_partner_select` identifies endpoint, root port, and host-bridge stream resource roles. `struct pci_ide_partner` stores requester ID ranges, stream index, memory/prefetchable address associations, default-stream state, and setup/enable tracking. `struct pci_ide_regs` holds encoded RID and address association registers. `struct pci_ide` represents a selective IDE stream, including endpoint device, per-partner settings, host-bridge stream allocation, stream ID, and sysfs name. `PCI_IDE_RESERVED_STREAM_ID` marks never-enabled idle streams.

## Control Flow
Callers set host-bridge stream capacity, allocate a stream with `pci_ide_stream_alloc()`, optionally register it, set it up for a device pair, enable/disable it, tear it down, unregister/free it, or use `pci_ide_stream_release()` via the `DEFINE_FREE` cleanup helper.

## Dependencies
References `struct pci_dev`, `struct pci_host_bridge`, and `struct pci_bus_region`, which come from PCI core headers in users of this API.

## Integration Points
Low-level PCI/TSM drivers implementing PCIe IDE_KM use this API to coordinate secure stream resources between endpoints, root ports, and host bridges.

## Risks
Requester ID and address associations must match the intended partner path. Stream IDs are shared resources; leaks or aliasing can break secure link establishment. Setup/enable flags determine teardown obligations and must be maintained accurately.

## Test/Build Signals
Build signals include IDE-capable PCI/TSM driver users. Runtime validation should cover stream allocation exhaustion, register encoding, setup/enable/disable/teardown ordering, and cleanup-helper release.
