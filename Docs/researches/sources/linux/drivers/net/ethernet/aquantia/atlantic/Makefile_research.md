# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/Makefile

## Purpose
Defines the kbuild object composition for the Marvell/aQuantia Atlantic AQtion Ethernet driver.

## Important APIs/Data Structures
`obj-$(CONFIG_AQTION) += atlantic.o` declares the linked driver object. `ccflags-y += -I$(src)` exposes local headers. `atlantic-objs` lists core objects: main netdev glue, NIC/PCI/vector/ring layers, hardware utilities, ethtool, drvinfo, filters, PHY, first- and second-generation hardware implementations, firmware helpers, low-level hardware register helpers, and MACsec API support. `atlantic-$(CONFIG_MACSEC)` adds `aq_macsec.o`; `atlantic-$(CONFIG_PTP_1588_CLOCK)` adds `aq_ptp.o`.

## Control Flow
kbuild links `atlantic.o` from the listed object set when `AQTION` is enabled. Optional object inclusion follows feature symbols, so runtime features line up with compiled support.

## Dependencies
Depends on the kernel build system, `CONFIG_AQTION`, `CONFIG_MACSEC`, `CONFIG_PTP_1588_CLOCK`, and the source files in `hw_atl`, `hw_atl2`, and `macsec` subdirectories.

## Integration Points
This file ties the public netdev front end (`aq_main.o`) to lower hardware generations and optional MACsec/PTP modules. It is the source of truth for which C files participate in the final driver object.

## Risks
Omitting an object can produce unresolved symbols or silently remove features. Always-built `macsec/macsec_api.o` means the low-level MACsec hardware API is part of the driver object even when high-level MACsec ops are disabled.

## Test/Build Signals
Validate builds for AQtion alone, AQtion with MACsec, and AQtion with PTP. Link failures or missing exported ops indicate object-list drift.
