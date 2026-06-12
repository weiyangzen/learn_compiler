# Research: sources/linux/drivers/net/wireless/realtek/rtw89/Makefile

## Purpose
This Makefile maps rtw89 Kconfig symbols to kernel module objects for the core driver, chip-family modules, bus transports, adapter glue modules, PM WoW support, and optional debug support.

## Important APIs/Data Structures
- `obj-$(CONFIG_RTW89_CORE) += rtw89_core.o` builds the shared core module from core, mac/mac_be, phy/phy_be, firmware, CAM, efuse, regulatory, SAR, coexistence, power-save, channel, SER, ACPI, and utility objects.
- `rtw89_core-$(CONFIG_PM) += wow.o` adds WoW only with PM.
- Chip modules include `rtw89_8851b.o`, `rtw89_8852a.o`, `rtw89_8852b_common.o`, `rtw89_8852b.o`, `rtw89_8852bt.o`, `rtw89_8852c.o`, and `rtw89_8922a.o`.
- Adapter glue modules include PCI `*e.o` and USB `*u.o` variants.
- Transport modules are `rtw89_pci.o` and `rtw89_usb.o`.

## Control Flow
There is no runtime control flow. Kbuild expands object lists according to selected Kconfig symbols and links each module from its `*-objs` or `*-y` object list.

## Dependencies
The Makefile depends on Kbuild syntax and the symbols defined in `Kconfig`. Object names must correspond to source files in the rtw89 directory.

## Integration Points
Kconfig selections feed this file to build the correct core/chip/transport/adapter combination. The included `acpi.o` connects the researched ACPI support into `rtw89_core`.

## Risks
Object-list drift causes missing symbols or unused source files. Shared components such as `rtw8852b_common.o` must be selected with all dependent chip variants. PM/debug conditional objects must match source-level `#ifdef` expectations.

## Test/Build Signals
Signals include successful module builds for each visible adapter config, no unresolved symbols between core/chip/transport modules, `wow.o` included only with PM, and `debug.o` included only with `CONFIG_RTW89_DEBUG`.
