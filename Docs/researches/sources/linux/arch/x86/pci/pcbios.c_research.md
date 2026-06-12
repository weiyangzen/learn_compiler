# Research: sources/linux/arch/x86/pci/pcbios.c

## Purpose
`pcbios.c` provides x86 access to legacy BIOS32 and PCI BIOS services. It discovers the BIOS entrypoints, exposes config-space read/write callbacks, and optionally fetches or programs BIOS interrupt-routing tables.

## Important APIs/data structures
- `union bios32`: on-memory BIOS32 service directory layout.
- `bios32_service()`: generic BIOS32 far-call dispatcher.
- `pci_find_bios()`: scans `0xe0000-0xfffff` for a valid BIOS32 structure and checks PCI BIOS presence.
- `pci_bios_access`: `struct pci_raw_ops` implementation using BIOS calls.
- `pcibios_get_irq_routing_table()` / `pcibios_set_irq_routing()`: exported BIOS IRQ routing helpers.

## Control flow
Initialization scans low firmware memory for the BIOS32 signature, validates length and checksum, marks the BIOS area executable, then issues `PCIBIOS_PCI_BIOS_PRESENT`. If present, the file installs BIOS-backed config-space ops. IRQ routing helpers allocate a temporary buffer, call the BIOS service, and translate returned data into Linux-owned structures.

## Dependencies
It depends on low-level x86 far calls, page attribute changes via `set_memory_x()`, and x86 PCI globals such as `pci_probe`, `pcibios_last_bus`, and `pci_config_lock`.

## Integration points
This is the last-resort config-space backend when direct type1/type2 or ECAM access is unsuitable. `irq.c` can also consume the BIOS IRQ routing table through the exported functions.

## Risks
It opens a writable and executable BIOS hole, which is deliberately tolerated only for legacy firmware paths. The code also trusts real-mode era firmware interfaces that can return inconsistent routing or config-space data.

## Test/build signals
Key runtime signals are `PCI BIOS revision ...`, `PCI BIOS area is rw and x`, and routing-table fetch messages. Build coverage is implicit through `CONFIG_PCI_BIOS` users and `pci_pcbios_init()`.
