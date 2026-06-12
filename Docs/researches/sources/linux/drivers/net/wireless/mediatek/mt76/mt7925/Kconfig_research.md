# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7925/Kconfig

## Purpose
This file defines the kernel configuration switches for MT7925 support. It separates common MT7925 code from PCIe and USB bus-specific drivers.

## Important APIs and Data Structures
- `CONFIG_MT7925_COMMON` is a hidden tristate selected by bus drivers. It selects `MT792x_LIB` and `WANT_DEV_COREDUMP`.
- `CONFIG_MT7925E` enables MT7925 PCIe support and depends on `MAC80211` and `PCI`.
- `CONFIG_MT7925U` enables MT7925 USB support, selects `MT792x_USB` and `MT7925_COMMON`, and depends on `MAC80211` and `USB`.

## Control Flow
There is no runtime control flow. Kconfig selection controls which objects are compiled and whether common code is pulled in. Enabling either bus driver selects the shared MT7925 core.

## Dependencies
The dependencies are mac80211 plus the relevant kernel bus subsystem. Common code depends on the mt792x library and device coredump support through `select`.

## Integration Points
The options are consumed by the local Makefile to build `mt7925-common.o`, `mt7925e.o`, and `mt7925u.o`. They also control visibility of module options in kernel configuration menus.

## Risks
- `MT7925_COMMON` is hidden, so missing `select` lines in a future bus option would silently omit shared objects.
- USB and PCIe support have separate dependencies; adding another bus will need a new option that selects the same common symbol.
- Help text describes 802.11be 2x2 operation and should stay aligned with actual hardware capability.

## Test and Build Signals
Build validation is Kconfig resolution for `MT7925E=m/y` and `MT7925U=m/y`, ensuring common code is selected and no unmet dependencies appear. Menuconfig visibility and module build output are the main signals.
