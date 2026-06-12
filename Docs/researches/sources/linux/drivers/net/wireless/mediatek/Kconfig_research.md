# Research: sources/linux/drivers/net/wireless/mediatek/Kconfig

## Purpose

This Kconfig file defines the top-level MediaTek wireless vendor menu. It gates the MediaTek-specific wireless driver options and includes Kconfig files for `mt7601u` and the broader `mt76` driver family.

## Important APIs and Data Structures

- `config WLAN_VENDOR_MEDIATEK` is a boolean vendor selector that defaults to `y`.
- `if WLAN_VENDOR_MEDIATEK` scopes nested MediaTek driver options.
- `source "drivers/net/wireless/mediatek/mt7601u/Kconfig"` includes the mt7601u USB driver options.
- `source "drivers/net/wireless/mediatek/mt76/Kconfig"` includes the mt76 family options.

## Control Flow

Kconfig evaluation shows the vendor prompt first. If selected, the nested source directives make individual MediaTek driver symbols visible to kernel configuration. If deselected, the nested driver choices are skipped.

## Dependencies

This file depends on the kernel Kconfig language and on the existence of the included MediaTek subdirectory Kconfig files. It does not build code directly.

## Integration Points

The symbol controls menu visibility under the wireless driver configuration hierarchy. The corresponding `Makefile` uses lower-level config symbols such as `CONFIG_MT7601U` and `CONFIG_MT76_CORE` to select built objects.

## Risks

- Disabling `WLAN_VENDOR_MEDIATEK` hides all nested MediaTek driver options but does not directly represent a built module.
- Missing or renamed sourced Kconfig files would break configuration parsing.

## Test/Build Signals

Configuration tests should verify that MediaTek wireless options appear when `WLAN_VENDOR_MEDIATEK=y` and disappear when it is `n`. Build impact is indirect through selected nested symbols.
