# Research: sources/linux/drivers/usb/phy/Makefile

## Purpose
This Makefile maps USB PHY Kconfig symbols to object files for the legacy USB PHY subsystem.

## Important APIs/Data Structures
The important entries are `obj-$(CONFIG_USB_PHY) += phy.o`, `obj-$(CONFIG_OF) += of.o`, and per-driver object selections such as `phy-ab8500-usb.o`, `phy-fsl-usb.o`, `phy-generic.o`, `phy-am335x-control.o`, `phy-am335x.o`, `phy-gpio-vbus-usb.o`, `phy-isp1301.o`, `phy-mxs-usb.o`, and `phy-keystone.o`.

## Control Flow
There is no runtime control flow. Build control flow is Kbuild expansion: enabled symbols include corresponding objects in the directory build. `of.o` is compiled whenever `CONFIG_OF` is enabled, independent of `USB_PHY`.

## Dependencies
The Makefile depends on symbols declared in `Kconfig` and elsewhere. It assumes source files named in each object rule exist in this directory.

## Integration Points
This is the concrete bridge from `drivers/usb/phy/Kconfig` selections to compiled drivers. It also pulls in helper files used by other USB code, especially `of.o` for `of_usb_get_phy_mode()`.

## Risks
Object entries must remain synchronized with Kconfig symbols; stale or missing entries cause selected drivers not to build. Since `of.o` is tied to all OF builds, changes to `of.c` can affect broader USB builds.

## Test/Build Signals
Primary validation is compiling configurations that enable each symbol. Link errors would reveal missing exports or mismatched object inclusion; all listed reports correspond to objects selected here except headers and Kconfig/Makefile.
