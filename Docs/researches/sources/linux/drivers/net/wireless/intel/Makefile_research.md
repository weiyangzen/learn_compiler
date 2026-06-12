# Research: sources/linux/drivers/net/wireless/intel/Makefile

## Purpose
This Makefile routes selected Intel wireless driver configuration symbols to their driver subdirectories.

## Important APIs/Data Structures
It adds `ipw2x00/` for `CONFIG_IPW2100` and `CONFIG_IPW2200`, `iwlegacy/` for `CONFIG_IWLEGACY`, and `iwlwifi/` for `CONFIG_IWLWIFI` and `CONFIG_IWLMEI`.

## Control Flow
Kbuild evaluates each `obj-$(CONFIG_*)` line. Enabled symbols add the corresponding subdirectory to the build; disabled symbols omit it. Multiple symbols may point to the same subdirectory.

## Dependencies
The file depends on Kbuild and the Kconfig symbols defined by the Intel wireless Kconfig hierarchy. It also depends on the subdirectories providing their own Makefiles.

## Integration Points
This is the build bridge from Intel wireless Kconfig selections to concrete driver directories. The `ipw2x00` subdirectory is entered when either old Intel PRO/Wireless driver is enabled.

## Risks
Because `ipw2x00/` can be added by either IPW symbol, build behavior must tolerate one or both drivers enabled. If `IWLMEI` points at `iwlwifi/`, that subdirectory must handle MEI-specific object selection internally. Symbol renames require coordinated Makefile updates.

## Test/Build Signals
Build configurations with each Intel driver family disabled, built-in, and modular. Verify the expected subdirectories are entered and no duplicate object-link issues occur when both `IPW2100` and `IPW2200` are enabled.
