# Research: sources/linux/drivers/net/ethernet/adaptec/Kconfig

## Purpose
This file defines the Adaptec Ethernet vendor menu and the Starfire/DuraLAN PCI adapter driver option.

## Important APIs/Data Structures
- `NET_VENDOR_ADAPTEC` is a boolean vendor gate defaulting to enabled and depending on `PCI`.
- `ADAPTEC_STARFIRE` is a tristate driver option depending on `PCI`.
- `ADAPTEC_STARFIRE` selects `CRC32` and `MII`.

## Control Flow
When sourced by the top-level Ethernet Kconfig, this file shows the Adaptec vendor gate on PCI-capable builds. If selected, users can enable the Starfire/DuraLAN driver, causing the Adaptec Makefile to build `starfire.o`.

## Dependencies
The Kconfig-level dependency is PCI. The driver also uses MII helpers and CRC32 for multicast hashing/filtering support, both selected here.

## Integration Points
This file is sourced from `drivers/net/ethernet/Kconfig`. Its `ADAPTEC_STARFIRE` symbol is consumed by `drivers/net/ethernet/adaptec/Makefile`.

## Risks
Because the vendor gate defaults to `y`, PCI builds expose this older driver unless the user disables Adaptec devices. Missing selects for helper libraries would surface as compile or link failures in `starfire.c`.

## Test/Build Signals
Expected signals are a visible Adaptec menu on PCI builds, a Starfire/DuraLAN tristate prompt, and `starfire.o` built when `CONFIG_ADAPTEC_STARFIRE` is enabled.
