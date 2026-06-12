# Research: sources/linux/drivers/phy/rockchip/Makefile

## Purpose

This Makefile maps Rockchip PHY Kconfig symbols to the object files built by Kbuild. It is the build integration point for the Rockchip PHY driver directory.

## Important APIs/Data Structures

The file uses Kbuild `obj-$(CONFIG_SYMBOL) += object.o` assignments. For this work item, key mappings include `CONFIG_PHY_ROCKCHIP_DP` to `phy-rockchip-dp.o`, `CONFIG_PHY_ROCKCHIP_DPHY_RX0` to `phy-rockchip-dphy-rx0.o`, `CONFIG_PHY_ROCKCHIP_EMMC` to `phy-rockchip-emmc.o`, `CONFIG_PHY_ROCKCHIP_INNO_CSIDPHY` to `phy-rockchip-inno-csidphy.o`, `CONFIG_PHY_ROCKCHIP_INNO_DSIDPHY` to `phy-rockchip-inno-dsidphy.o`, `CONFIG_PHY_ROCKCHIP_INNO_HDMI` to `phy-rockchip-inno-hdmi.o`, and `CONFIG_PHY_ROCKCHIP_INNO_USB2` to `phy-rockchip-inno-usb2.o`.

## Control Flow

There is no runtime control flow. Kbuild expands each `obj-*` assignment based on the configured symbol value. Built-in selections are linked into the kernel image; module selections produce loadable modules.

## Dependencies

The Makefile assumes dependencies are expressed in `Kconfig`. It does not encode ordering or shared library dependencies itself; each C file includes and links against kernel subsystems selected by its Kconfig symbol.

## Integration Points

The file integrates Rockchip PHY source files with the kernel's recursive build system. It must remain synchronized with Kconfig symbol names and source filenames, including drivers outside this subset such as Naneng combo PHY, PCIe, Samsung DCPHY/HDPTX, Type-C, legacy USB, and USBDP.

## Risks

Any mismatch between Kconfig symbol, object filename, or source filename breaks expected builds. Alignment and ordering are cosmetic, but missing an `obj-*` line means a visible Kconfig option will not build anything. Adding an object without a Kconfig option can make it unreachable.

## Test/Build Signals

Build signals are direct: enabling each `CONFIG_PHY_ROCKCHIP_*` symbol should compile the corresponding `.c` file into the named object. `make M=drivers/phy/rockchip` style module builds and full kernel builds should agree with the Kconfig-to-object mapping.
