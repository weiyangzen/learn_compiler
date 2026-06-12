# Research: sources/linux/drivers/net/ethernet/dlink/dl2k.h

## Purpose

`dl2k.h` is the hardware and private-state contract for the DL2000/Rio gigabit Ethernet driver implemented in `dl2k.c`. It defines register offsets, bit masks, descriptor formats, EEPROM layout, PHY/PCS constants, PCI IDs, ring sizing, MTU limits, and the driver's `struct netdev_private`.

## Important APIs/data structures

- `enum dl2x_offsets` names MMIO register offsets for DMA, MAC, PHY, interrupt, EEPROM, VLAN, multicast hash, and statistics access.
- Bit enums such as `IntStatus_bits`, `ReceiveMode_bits`, `MACCtrl_bits`, `ASICCtrl_*_bits`, `TFC_bits`, and `RFS_bits` define descriptor and register control/status fields.
- `SROM_t` describes the EEPROM/SROM layout used to read MAC address, adapter metadata, LED mode, and CRC.
- `struct netdev_desc` is the three-field 64-bit descriptor used for both TX and RX rings: next descriptor pointer, status/control, and fragment address/length.
- `struct netdev_private` stores ring pointers, skb arrays, DMA addresses, BAR mappings, locks, PHY/media state, module-parameter-derived options, timer, EEPROM-derived metadata, and RMON capability.
- `rio_pci_tbl[]` lists supported D-Link/Sundance PCI device IDs and marks IP1000A variants through `driver_data`.

## Control flow

This header does not execute control flow by itself, but it shapes all major control paths in `dl2k.c`. Probe uses `rio_pci_tbl`, `SROM_t`, register offsets, and private fields while discovering hardware. Open and close use ring size constants, descriptor layout, and private skb arrays. TX uses `TFC_bits` to set descriptor control fields, RX uses `RFS_bits` to interpret completion status, and interrupt/link/stat handlers use the named register and bit definitions.

## Dependencies

The header includes Linux kernel APIs for modules, PCI, netdevice, ethernet addresses, skbs, CRC32, ethtool, MII, bit operations, I/O access, userspace copying, delays, spinlocks, and timers. It is tightly coupled to `dl2k.c`; changing field names, register constants, or descriptor sizes affects almost every driver path.

## Integration points

`rio_pci_tbl[]` integrates with the PCI core and `MODULE_DEVICE_TABLE()`. `struct netdev_private` is allocated as private storage by `alloc_etherdev()` and accessed through `netdev_priv()`. Register definitions integrate the software driver with the DL2000 hardware programming model. MII/PCS constants connect the private media negotiation code to standard PHY register layouts.

## Risks

The descriptor and register definitions are hardware ABI and must remain exact. Ring size constants drive coherent allocation size, index wrap logic, and queue-stop thresholds; changing them requires auditing all arithmetic. `struct netdev_private` contains bitfields and state shared among interrupt, timer, TX, RX, ioctl, and PM paths, so lock ownership matters. The PCI table mixes raw IDs and `PCI_VDEVICE()` entries; incorrect `driver_data` changes can skip IP1000A-specific setup. The header includes an `extern`-like PCI table definition rather than a declaration, so it is intended for this single driver translation unit.

## Test/build signals

The primary build signal is successful compilation of `dl2k.c` with this header and no descriptor-size or missing-symbol errors. Runtime validation includes correct PCI ID matching, EEPROM MAC parsing, ring DMA setup, multicast hash programming, interrupt status decoding, VLAN and jumbo-frame behavior, and PHY/PCS negotiation on both copper and fiber variants.
