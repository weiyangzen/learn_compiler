# Research: sources/linux/drivers/net/ethernet/aquantia/Kconfig

## Purpose
Defines Kconfig options that expose aQuantia/Marvell AQtion Ethernet support in the Linux network-driver menu.

## Important APIs/Data Structures
`NET_VENDOR_AQUANTIA` is a vendor-menu boolean enabled by default; it does not build a driver by itself. `AQTION` is a tristate driver option for AQtion Ethernet cards. Its dependencies require `PCI` and require MACsec compatibility through `MACSEC || MACSEC=n`.

## Control Flow
Kconfig control flow is declarative. When `NET_VENDOR_AQUANTIA` is enabled, `AQTION` appears. If `AQTION=y` or `m`, the Makefile layer builds the Atlantic driver objects according to the selected feature symbols.

## Dependencies
Depends on the kernel Kconfig system, PCI support, and optional MACsec symbol constraints. It is consumed by `drivers/net/ethernet/aquantia/Makefile` and the Atlantic subdirectory Makefile.

## Integration Points
Integrates AQtion into the Ethernet driver configuration hierarchy. The `AQTION` symbol controls `obj-$(CONFIG_AQTION)` inclusion of the Atlantic driver and enables conditional compilation of MACsec/PTP objects in the lower Makefile.

## Risks
The vendor boolean defaulting to `y` exposes menu entries broadly but does not force driver builds. The MACsec dependency avoids invalid built-in/module combinations; changing it can create link failures if MACsec ops are referenced without available support.

## Test/Build Signals
Configuration tests should verify `AQTION=m`, `AQTION=y`, and disabled states. Build output should include `atlantic/` only when `CONFIG_AQTION` is enabled and should honor MACsec availability constraints.
