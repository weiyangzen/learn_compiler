# Research: sources/linux/drivers/net/wireless/mediatek/Makefile

## Purpose

This Makefile routes MediaTek wireless build targets to the mt7601u and mt76 subdirectories based on selected Kconfig symbols.

## Important APIs and Data Structures

- `obj-$(CONFIG_MT7601U) += mt7601u/` builds the mt7601u directory when enabled.
- `obj-$(CONFIG_MT76_CORE) += mt76/` builds the mt76 directory when the mt76 core is enabled.

## Control Flow

The kernel build system expands `obj-y` or `obj-m` entries based on symbol values. Enabled built-in or module symbols cause traversal into the respective subdirectories.

## Dependencies

This file depends on Kbuild syntax and on `CONFIG_MT7601U` and `CONFIG_MT76_CORE` being defined by Kconfig. It assumes the referenced subdirectories provide their own Makefiles.

## Integration Points

It connects the top-level MediaTek wireless directory to driver-family sub-builds. The `mt76/Makefile` further decomposes the mt76 core and chip-specific modules.

## Risks

- If `CONFIG_MT76_CORE` is selected by a chip driver, the whole mt76 core directory is included.
- Incorrect symbol names or directory paths would silently omit expected driver builds or fail Kbuild traversal.

## Test/Build Signals

Build verification is straightforward: enabling `MT7601U` should enter `mt7601u/`, and enabling any mt76 driver that selects `MT76_CORE` should enter `mt76/`.
