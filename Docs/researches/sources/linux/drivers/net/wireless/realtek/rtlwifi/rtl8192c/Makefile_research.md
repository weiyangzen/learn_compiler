# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192c/Makefile

## Purpose

This Makefile builds the shared `rtl8192c-common` object used by Realtek 8192C/8188C-family rtlwifi drivers. It groups common dynamic-management, firmware, PHY, and module metadata sources behind `CONFIG_RTL8192C_COMMON`.

## Important APIs/Data Structures

The key build variables are `rtl8192c-common-objs` and `obj-$(CONFIG_RTL8192C_COMMON)`. The object list includes `main.o`, `dm_common.o`, `fw_common.o`, and `phy_common.o`.

## Control Flow

There is no runtime flow. Kbuild evaluates the object list and links `rtl8192c-common.o` when the config symbol is enabled.

## Dependencies

It depends on Linux Kbuild conventions and the `CONFIG_RTL8192C_COMMON` configuration symbol. The listed objects must compile together and export the shared symbols consumed by bus/chip-specific drivers.

## Integration Points

`dm_common.c` and `fw_common.c` provide exported GPL symbols for dynamic management and firmware/H2C behavior. `main.c` supplies module metadata. `phy_common.o` is listed here but is outside this work item; it is part of the same common object and is referenced by `dm_common.c`.

## Risks

Removing an object from this list can create unresolved symbols in dependent drivers. Adding common objects increases the linked surface for every config user. Since this Makefile is small, ordering and config gating are the main concerns.

## Test/Build Signals

Build validation is enabling `CONFIG_RTL8192C_COMMON` and confirming `rtl8192c-common.o` links with no missing symbols. Downstream drivers that depend on the common object should also load and exercise firmware, PHY, and dynamic-management paths.
