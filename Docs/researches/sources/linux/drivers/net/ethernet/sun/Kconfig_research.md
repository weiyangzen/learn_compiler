# Research: sources/linux/drivers/net/ethernet/sun/Kconfig

## Purpose

This Kconfig file defines the configuration menu for Sun Ethernet drivers. It gates the vendor menu and exposes individual driver options for classic Sun SBUS/PCI devices, Sun virtual networking, LDoms virtual switch support, and Neptune 10G Ethernet.

## Important APIs/data structures

The top-level symbol is `NET_VENDOR_SUN`, a boolean vendor-menu gate defaulting to `y` when Sun-relevant buses or platforms are present. Driver symbols include `HAPPYMEAL`, `SUNBMAC`, `SUNQE`, `SUNGEM`, `CASSINI`, `SUNVNET_COMMON`, `SUNVNET`, `LDMVSW`, and `NIU`.

Dependencies encode bus/platform requirements such as `SBUS`, `PCI`, `SUN_LDOMS`, and `INET`. Several drivers select `CRC32`, and `SUNGEM` selects `SUNGEM_PHY`.

## Control flow

Kconfig evaluation first determines whether `NET_VENDOR_SUN` is visible through its platform dependencies. If selected, the nested `if NET_VENDOR_SUN` block exposes the per-driver tristate options. Module names are documented in help text for some drivers.

## Dependencies

The file depends on the kernel Kconfig system and symbols defined elsewhere for platform buses and shared networking support. It does not include source code directly; it controls which objects the Makefile can build through matching `CONFIG_*` symbols.

## Integration points

The matching Makefile consumes these symbols via `obj-$(CONFIG_...)` assignments. The broader networking configuration includes this vendor menu so users can enable Sun network device support through normal kernel configuration.

## Risks

`NET_VENDOR_SUN=n` hides all nested device options even if individual hardware support would otherwise be possible. Default `m` on `SUNVNET_COMMON`, `SUNVNET`, and `LDMVSW` can produce modules automatically when dependencies are met and the vendor menu is enabled. Missing dependency or select relationships would surface as build failures or unavailable menu options.

## Test/build signals

Configuration tests should verify symbol visibility under SBUS, PCI, and SUN_LDOMS combinations. Build signals are that enabled symbols produce the expected objects in the Sun Ethernet Makefile and required helper selections such as `CRC32` and `SUNGEM_PHY` are present.
