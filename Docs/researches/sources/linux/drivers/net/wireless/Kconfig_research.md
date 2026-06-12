# Research: sources/linux/drivers/net/wireless/Kconfig

## Purpose
This Kconfig file defines the top-level Wireless LAN driver menu and includes vendor-specific wireless driver configuration files.

## Important APIs/Data Structures
- `menuconfig WLAN` gates the wireless driver subtree.
- Dependencies: `!S390` and `NET`.
- Selection: `WIRELESS`.
- Vendor `source` lines include ADMtek, Atheros, Broadcom, Intel, Realtek, virtual wireless, and other wireless driver families.

## Control Flow
Kconfig evaluation shows the Wireless LAN menu when networking is enabled and the architecture is not S390. If `WLAN` is enabled, the nested vendor Kconfig files are parsed and their options become available.

## Dependencies
It depends on the Kconfig language and the broader kernel networking configuration symbols.

## Integration Points
- Includes `drivers/net/wireless/admtek/Kconfig`, which defines `CONFIG_ADM8211`.
- The paired wireless Makefile builds vendor directories based on the vendor symbols selected by these Kconfig files.

## Risks
- Removing or misordering `source` entries can hide drivers from configuration.
- The default `y` for `WLAN` influences menu visibility but individual drivers still depend on their own symbols.
- Help text links and descriptions can become stale independently of build behavior.

## Test/Build Signals
- `make menuconfig`/`oldconfig` should expose the wireless driver menu.
- Build signal is that enabled vendor configs produce matching Makefile traversal.
