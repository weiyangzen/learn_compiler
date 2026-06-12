# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723com/Makefile

## Purpose
This Makefile builds the shared RTL8723 common module used by RTL8723AE and RTL8723BE code. It groups common main, dynamic-management, firmware, and PHY routines under `rtl8723-common.o`.

## Important APIs/Data Structures
- `rtl8723-common-objs` lists `main.o`, `dm_common.o`, `fw_common.o`, and `phy_common.o`.
- `obj-$(CONFIG_RTL8723_COMMON) += rtl8723-common.o` ties the object to the kernel configuration symbol.

## Control Flow
Kbuild uses this file during compilation. When `CONFIG_RTL8723_COMMON` is enabled, the four object files are linked into `rtl8723-common.o` and made available to chip-specific rtlwifi modules.

## Dependencies
- Depends on Kbuild configuration selecting `CONFIG_RTL8723_COMMON`.
- The common object exports symbols consumed by RTL8723AE/RTL8723BE modules.

## Integration Points
- `rtl8723be/sw.c`, `rtl8723be/rf.c`, and other chip files include headers from `rtl8723com` and call exported common functions.
- The module metadata in `main.c` describes the shared common routines.

## Risks
- Removing an object from the list can create unresolved symbols in chip-specific modules.
- Enabling chip-specific drivers without the common config would break linkage unless Kconfig selects it.

## Test/Build Signals
- Build signal: `CONFIG_RTL8723_COMMON` produces `rtl8723-common.o` without unresolved symbols.
- Integration signal: RTL8723AE/BE driver modules link and load with common exported functions available.
