# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/Makefile

## Purpose
This Makefile routes brcm80211 builds into the common utility, FullMAC, and SoftMAC subdirectories and applies a debug compile flag when Broadcom debugging is enabled.

## Important APIs/Data Structures
It sets `subdir-ccflags-$(CONFIG_BRCMDBG) += -DDEBUG` and maps `CONFIG_BRCMUTIL`, `CONFIG_BRCMFMAC`, and `CONFIG_BRCMSMAC` to the `brcmutil/`, `brcmfmac/`, and `brcmsmac/` directories.

## Control Flow
Kbuild evaluates the config symbols and descends into selected directories. If `CONFIG_BRCMDBG` is set, all subdirectory compilations inherit `-DDEBUG`.

## Dependencies
The Makefile depends on symbols defined by the brcm80211 and brcmfmac Kconfig files. The actual object lists live in the selected subdirectories.

## Integration Points
This is the build integration point between the kernel wireless Broadcom directory and brcm80211 driver families. It ensures shared utility code can be built independently of the specific SoftMAC or FullMAC driver.

## Risks
Incorrect object routing can omit common utilities needed by selected drivers. The broad `subdir-ccflags` setting affects all children, so debug-only code changes can alter both brcmsmac and brcmfmac builds.

## Test/Build Signals
Build with `CONFIG_BRCMUTIL`, `CONFIG_BRCMFMAC`, `CONFIG_BRCMSMAC`, and `CONFIG_BRCMDBG` in built-in and module combinations. Check that selected subdirectories are entered and debug builds receive `-DDEBUG`.
