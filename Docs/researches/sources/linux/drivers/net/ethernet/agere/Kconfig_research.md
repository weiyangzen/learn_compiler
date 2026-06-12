# Research: sources/linux/drivers/net/ethernet/agere/Kconfig

## Purpose
This file defines the Agere Ethernet vendor menu and the ET-1310 Gigabit Ethernet driver option.

## Important APIs/Data Structures
- `NET_VENDOR_AGERE` is a boolean vendor gate defaulting to enabled and depending on `PCI`.
- `ET131X` is a tristate option for Agere ET-1310 adapters.
- `ET131X` depends on `PCI` and selects `PHYLIB` and `CRC32`.

## Control Flow
The top-level Ethernet Kconfig sources this file. On PCI-capable builds, users can enable the Agere vendor gate and then the ET131X driver. The local Makefile uses `CONFIG_ET131X` to build `et131x.o`.

## Dependencies
Kconfig dependencies are PCI, PHYLIB, and CRC32. The corresponding driver source is not part of this work item, but the selected libraries indicate PHY management and CRC-based filtering needs.

## Integration Points
This file is sourced from `drivers/net/ethernet/Kconfig` and feeds `drivers/net/ethernet/agere/Makefile`. It contributes the `CONFIG_ET131X` symbol used by Kbuild.

## Risks
The vendor gate defaults to enabled on PCI builds, so the prompt is broadly visible. If the ET131X source changes helper-library usage, this Kconfig must be kept in sync.

## Test/Build Signals
Expected signals are a visible Agere menu on PCI builds, an ET-1310 tristate option, and `et131x.o` built when `CONFIG_ET131X` is enabled.
