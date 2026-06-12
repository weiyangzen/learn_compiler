# Research: sources/linux/drivers/net/ethernet/Kconfig

## Purpose
This file is the top-level Kconfig menu for Ethernet LAN device drivers. It gates all Ethernet driver configuration behind `ETHERNET`, declares the common `MDIO` tristate symbol, sources vendor submenus, and defines a few standalone Ethernet driver options that live directly under `drivers/net/ethernet`.

## Important APIs/Data Structures
- `menuconfig ETHERNET` is a boolean option depending on `NET` and defaulting to enabled.
- `config MDIO` is a shared tristate helper symbol.
- `source "drivers/net/ethernet/.../Kconfig"` entries import vendor-specific configuration menus.
- Standalone symbols in this file include `CX_ECAT`, `JME`, `KORINA`, `LANTIQ_ETOP`, `LANTIQ_XRX200`, `FEALNX`, `ETHOC`, and `OA_TC6`.

## Control Flow
Kconfig evaluation first exposes `ETHERNET` when networking is enabled. If selected, the file declares helper symbols, then presents vendor submenus and standalone driver options in order. Each sourced vendor file contributes its own vendor gate and driver symbols. The final `endif` closes the Ethernet-only scope.

## Dependencies
The file depends on Kconfig infrastructure and the presence of all sourced vendor Kconfig files. Individual symbols add dependencies such as `PCI`, `SPI`, `X86`, `SOC_TYPE_XWAY`, `HAS_IOMEM`, `HAS_DMA`, `NET_SWITCHDEV` through sourced files, and select helper libraries such as `CRC32`, `MII`, `PHYLIB`, and `BITREVERSE`.

## Integration Points
This file integrates with the Ethernet Makefile by defining symbols later consumed as `CONFIG_*` build gates. It also integrates vendor subtrees, including `actions`, `adaptec`, `aeroflex`, `agere`, and `adi` from this work item. The `OA_TC6` option integrates an OPEN Alliance TC6 framework object built at the top Ethernet directory.

## Risks
Missing or renamed sourced Kconfig files break menu generation. Symbol placement affects user-visible menu grouping and defaults. Vendor symbols can be skipped entirely when parent dependencies fail, so driver build availability depends on both this top-level gate and per-vendor gates. Standalone options here must remain synchronized with Makefile object names.

## Test/Build Signals
Useful signals are `make menuconfig` or Kconfig parsing without missing source errors, expected Ethernet vendor menus under `ETHERNET`, and generated `.config` symbols matching Makefile build rules. Build failures for standalone drivers can indicate stale `select`, `depends on`, or object-name mappings.
