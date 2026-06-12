# Research: sources/linux/drivers/ipack/Kconfig

## Purpose
This Kconfig file introduces the top-level IndustryPack bus configuration menu and gates the carrier/device submenus behind `IPACK_BUS`.

## Important APIs/data structures
The key symbol is `IPACK_BUS`, a tristate option named "IndustryPack bus support". It depends on `HAS_IOMEM`, reflecting that the bus core and drivers map device spaces. The file also includes `drivers/ipack/carriers/Kconfig` and `drivers/ipack/devices/Kconfig`.

## Control flow
Kconfig evaluation first exposes `IPACK_BUS`. When enabled, the `if IPACK_BUS` block sources carrier-board options and module/device options. When disabled, downstream IndustryPack carrier and device options are not visible from this menu.

## Dependencies
The only direct dependency is `HAS_IOMEM`. Downstream dependencies such as PCI or TTY are delegated to the sourced Kconfig files.

## Integration points
The symbol drives `drivers/ipack/Makefile`, which builds `ipack.o` when `CONFIG_IPACK_BUS` is selected. It also acts as the parent feature gate for TPCI-200 carrier support and IPOCTAL serial device support.

## Risks
Because all lower-level IndustryPack options are hidden behind this symbol, a missing `HAS_IOMEM` dependency or an incorrectly disabled bus option prevents all carrier and device drivers from appearing. The help text frames this as an industrial-control feature and advises saying no if unsure.

## Test/build signals
Configuration tests should verify that `CONFIG_IPACK_BUS=m/y` exposes the carrier and device menus and that disabling it suppresses them. Build output should include `drivers/ipack/ipack.o` only when this symbol is enabled.
