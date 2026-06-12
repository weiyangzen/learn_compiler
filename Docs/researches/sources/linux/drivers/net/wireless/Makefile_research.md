# Research: sources/linux/drivers/net/wireless/Makefile

## Purpose
This Makefile routes wireless driver builds into vendor subdirectories based on Kconfig symbols.

## Important APIs/Data Structures
- `obj-$(CONFIG_WLAN_VENDOR_ADMTEK) += admtek/` and similar lines gate vendor directory traversal.
- `obj-$(CONFIG_WLAN) += virtual/` builds virtual wireless drivers when WLAN is enabled.

## Control Flow
During kbuild, each `obj-$(CONFIG_...)` expression expands to include or skip a subdirectory. Vendor-specific Makefiles then decide which objects to build.

## Dependencies
It depends on symbols defined by `drivers/net/wireless/Kconfig` and nested vendor Kconfigs.

## Integration Points
- Integrates with `drivers/net/wireless/admtek/Makefile` for `adm8211.o`.
- Serves as the build counterpart to the top-level wireless Kconfig menu.

## Risks
- Missing a vendor directory here means Kconfig can expose a driver that never builds.
- Stale symbols in this Makefile can silently skip expected objects.

## Test/Build Signals
- Enabling a vendor symbol should cause kbuild to descend into that vendor directory.
- `CONFIG_WLAN_VENDOR_ADMTEK=y` or module-relevant builds should include `drivers/net/wireless/admtek/`.
