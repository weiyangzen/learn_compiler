# Research: sources/linux/drivers/phy/ti/Makefile

## Purpose

`drivers/phy/ti/Makefile` maps TI PHY Kconfig symbols to the object files that should be built. It is the build-system companion to `drivers/phy/ti/Kconfig`.

The file contains no runtime logic; its purpose is to include the correct TI PHY driver objects in built-in kernel or module builds according to `.config`.

## Important APIs And Data Structures

The important data structure is the set of `obj-$(CONFIG_...) += ...` assignments. Each assignment ties one configuration symbol to one object file:

`CONFIG_PHY_DA8XX_USB` builds `phy-da8xx-usb.o`; `CONFIG_PHY_DM816X_USB` builds `phy-dm816x-usb.o`; `CONFIG_OMAP_CONTROL_PHY` builds `phy-omap-control.o`; `CONFIG_OMAP_USB2` builds `phy-omap-usb2.o`; `CONFIG_TI_PIPE3` builds `phy-ti-pipe3.o`; `CONFIG_PHY_TUSB1210` builds `phy-tusb1210.o`; `CONFIG_TWL4030_USB` builds `phy-twl4030-usb.o`; `CONFIG_PHY_AM654_SERDES` builds `phy-am654-serdes.o`; `CONFIG_PHY_TI_GMII_SEL` builds `phy-gmii-sel.o`; and `CONFIG_PHY_J721E_WIZ` builds `phy-j721e-wiz.o`.

## Control Flow

During kernel build, Kbuild expands each `obj-y` or `obj-m` contribution based on the final value of the corresponding `CONFIG_*` symbol. Built-in symbols add their objects to the built-in driver set; module symbols produce loadable modules.

The order in the file is the link/build order for built-in objects in this directory, but there are no composite multi-object modules in this Makefile.

## Dependencies

This Makefile depends on `drivers/phy/ti/Kconfig` defining the referenced symbols and on each named `.c` file existing in the same directory. Dependency correctness for helper frameworks is handled in Kconfig, not here.

The Makefile uses standard kernel Kbuild syntax and inherits all directory-level build rules from the surrounding kernel build system.

## Integration Points

The primary integration point is with `Kconfig`: each object line has a matching configuration entry in `drivers/phy/ti/Kconfig`.

It also integrates with the parent PHY subsystem Makefile, which descends into the TI directory when TI PHY drivers are part of the configured build. The resulting objects register their drivers with platform, USB, PHY, mux, or related subsystems at runtime.

## Risks

If a Kconfig symbol is renamed without updating this Makefile, the driver will stop building. If an object filename changes without updating the assignment, the build will fail when the symbol is enabled.

Because the file has one object per symbol, shared code cannot be silently linked unless explicitly added. Adding a new TI PHY driver requires updating both Kconfig and this Makefile.

Object order is usually not significant for modular drivers, but built-in initialization order can matter if drivers rely on initcall ordering outside normal deferred probing.

## Test And Build Signals

Build signals include enabling each TI PHY Kconfig symbol and observing the expected object compiled or module produced. `make drivers/phy/ti/` should include only objects whose `CONFIG_*` symbols are enabled.

Maintenance signals include a one-to-one match between Kconfig driver entries and Makefile assignments, no stale object filenames, and no missing object line for newly added TI PHY source files.
