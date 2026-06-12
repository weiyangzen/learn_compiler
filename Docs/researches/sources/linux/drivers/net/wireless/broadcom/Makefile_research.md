# Research: sources/linux/drivers/net/wireless/broadcom/Makefile

## Purpose
This Makefile connects Broadcom wireless configuration symbols to the driver subdirectories that should be descended into by kbuild.

## Important APIs and Data Structures
The relevant kbuild variables are `obj-$(CONFIG_B43)`, `obj-$(CONFIG_B43LEGACY)`, `obj-$(CONFIG_BRCMFMAC)`, and `obj-$(CONFIG_BRCMSMAC)`. Both `BRCMFMAC` and `BRCMSMAC` add the shared `brcm80211/` directory.

## Control Flow
During kbuild, enabled configuration symbols expand their corresponding `obj-*` entries and cause the build system to visit `b43/`, `b43legacy/`, or `brcm80211/`.

## Dependencies
The file depends on kbuild semantics and the configuration symbols defined in the included Kconfig hierarchy. It assumes the listed subdirectories provide their own Makefiles.

## Integration Points
This is the build integration layer between Broadcom wireless Kconfig choices and actual compilation of Broadcom driver code.

## Risks
The shared `brcm80211/` entry is selected by two symbols, so that subdirectory Makefile must correctly handle both fullmac and softmac selections. Path or symbol mismatches would silently omit a driver from the build.

## Test and Build Signals
Enabling `CONFIG_B43` should descend into `b43/`; enabling `CONFIG_B43LEGACY` should descend into `b43legacy/`; enabling either `CONFIG_BRCMFMAC` or `CONFIG_BRCMSMAC` should descend into `brcm80211/`.
