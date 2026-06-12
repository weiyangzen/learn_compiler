# Research: sources/linux/drivers/net/ethernet/brocade/bna/bfa_defs.h

## Purpose
`bfa_defs.h` collects shared BFA adapter, IOC, manufacturing, PCI, capability, and flash definitions. It is a common schema header used by IOC code, firmware mailbox handling, and user-visible adapter attribute paths.

## Important APIs/data structures
- `BFA_VERSION_LEN` and adapter string-size enums define fixed buffer sizes.
- `struct bfa_adapter_attr` reports manufacturer, serial, card type, model, WWN, versions, VPD, MAC, port count, speed, PCIe details, and capabilities.
- `struct bfa_ioc_driver_attr`, `struct bfa_ioc_pci_attr`, `struct bfa_ioc_stats`, and `struct bfa_ioc_attr` describe IOC driver, PCI, statistics, and combined attribute data.
- `enum bfa_ioc_state`, `enum bfa_ioc_type`, `enum bfa_mode`, and capability masks encode IOC lifecycle and adapter personality.
- `struct bfa_mfg_block` defines the big-endian manufacturing block, including serial/part data, date, WWN/MAC allocation, card type, capabilities, media/mode, and checksum.
- Flash constants define partition table sizing, total flash size, and firmware/manufacturing partition identifiers.

## Control flow
This file is declarative. Runtime code fills these structures from firmware attributes, manufacturing flash/VPD, and PCI information. IOC state values are mapped from internal firmware/driver state machines into exported attributes.

## Dependencies
It includes `cna.h`, `bfa_defs_status.h`, and `bfa_defs_mfg_comm.h`. It also relies on Ethernet address length, Fibre Channel symbolic-name sizing, PCI device IDs, packed-structure support, and endian handling in consumers.

## Integration points
`bfa_ioc.c` populates `struct bfa_ioc_attr` from firmware and PCI data. Manufacturing and VPD definitions integrate with flash-reading code. Capability and PCI ID macros guide mode selection between HBA, CNA, and NIC personalities.

## Risks
Several structures mirror firmware or flash layout, so padding, packing, size, and endian assumptions are critical. `bfa_defs.h` and `bfa_defs_mfg_comm.h` include each other through guards, which works but makes dependency order fragile. Fixed string lengths must match firmware and management tooling expectations.

## Test/build signals
Build signals are successful compilation of IOC, flash, and BNA code using these definitions. Runtime signals include correct adapter attribute reporting, valid manufacturing/VPD parsing, accurate IOC state/mode/capability reporting, and safe flash partition addressing.
