# Research: sources/linux/arch/parisc/kernel/pci.c

## Purpose
`pci.c` is the PA-RISC PCI host glue layer. It connects generic Linux PCI probing and device enablement to platform-provided host-bus-adapter operations, supplies port-I/O accessors, and applies PA-RISC-specific setup rules for latency timers, bridge control, and resource alignment.

## Important APIs/Data Structures
The file exposes the standard port I/O entry points `inb/inw/inl` and `outb/outw/outl`, each implemented through `struct pci_port_ops *pci_port` and the `parisc_pci_hba[]` table. It also provides `pcibios_init`, `pcibios_fixup_bus`, `pcibios_set_master`, `pcibios_init_bridge`, `pcibios_align_resource`, `pcibios_enable_device`, and `pcibios_register_hba`. The important state is the HBA registry: `pci_hba_count`, `PCI_HBA_MAX`, and `parisc_pci_hba[]`, plus the externally supplied `struct pci_bios_ops *pci_bios`.

## Control Flow
At boot, `pcibios_init` calls the platform BIOS backend's `init` hook if present and seeds `pci_cache_line_size`. As buses are scanned, `pcibios_fixup_bus` delegates per-bus adjustments to the firmware/backend layer. Driver-facing enablement flows through `pcibios_enable_device`, which first enables BAR resources and then ensures SERR/PARITY bits are set in PCI command space. Bridge-class devices can be further normalized by `pcibios_init_bridge`, which sets secondary latency and bridge-control flags. Port I/O accessors decode the synthetic PA-RISC port address into an HBA index; bus 0 may be diverted to EISA if configured.

## Dependencies
This file depends on generic PCI core types and helper functions, on PA-RISC-specific `pci_port_ops` and `pci_bios_ops` implementations supplied elsewhere, and optionally on EISA support. It also uses platform constants such as `PCIBIOS_MIN_IO`, `PCIBIOS_MIN_MEM`, and the encoded-port macros `PCI_PORT_HBA` and `PCI_PORT_ADDR`.

## Integration Points
The entire PA-RISC PCI stack passes through this file. Host controller drivers register their `pci_hba_data` via `pcibios_register_hba`; firmware-specific code populates `pci_bios` and `pci_port`; generic PCI scanning and driver enablement call back into the exported `pcibios_*` hooks; and all legacy port-I/O users on the architecture land in these `in*`/`out*` wrappers.

## Risks
The file trusts platform backends heavily. If `pci_bios` or `pci_port` is unset or only partially implemented, the architecture can probe incompletely or silently lose I/O access. The HBA table is capped at 32 entries, so unexpected platform scaling would fail noisily. Because PA-RISC multiplexes EISA and PCI port space through a shared interface, address decoding mistakes could route accesses to the wrong bus type without an obvious compile-time signal.

## Test/Build Signals
Build-time validation comes from successful registration of platform PCI backends and from generic PCI code resolving the `pcibios_*` hooks. Runtime signals include successful bus enumeration, working port-space access for devices and EISA where present, sane bridge-control logs from `pcibios_init_bridge`, and correct device enablement without parity/SERR regressions. There are no dedicated tests here; enumeration and driver bring-up are the main signals.
