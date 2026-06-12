# Research: sources/linux/drivers/phy/allwinner/Makefile

## Purpose

This Makefile maps Allwinner PHY Kconfig symbols to their driver object files.

## Important APIs/Data Structures

- `CONFIG_PHY_SUN4I_USB` builds `phy-sun4i-usb.o`.
- `CONFIG_PHY_SUN6I_MIPI_DPHY` builds `phy-sun6i-mipi-dphy.o`.
- `CONFIG_PHY_SUN9I_USB` builds `phy-sun9i-usb.o`.
- `CONFIG_PHY_SUN50I_USB3` builds `phy-sun50i-usb3.o`.

## Control Flow

- Kbuild evaluates each `obj-$(CONFIG_...)` assignment after the top-level PHY Makefile descends into this directory.
- Only enabled tristate symbols produce built-in or module objects.

## Dependencies

- Symbols are defined in `drivers/phy/allwinner/Kconfig`.
- The top-level PHY Makefile must include the `allwinner/` subdirectory.

## Integration Points

- This is the direct build bridge between Allwinner PHY Kconfig options and driver source files.
- Module names are derived from the object names when symbols are built as modules.

## Risks

- A stale object filename would make a selected Kconfig option fail at build time.
- New Allwinner PHY Kconfig symbols need matching Makefile entries or they will not build.

## Test/Build Signals

- Enabling all four Allwinner PHY symbols should build all four object files.
- `make M=drivers/phy/allwinner` should validate the directory-local object mappings.
