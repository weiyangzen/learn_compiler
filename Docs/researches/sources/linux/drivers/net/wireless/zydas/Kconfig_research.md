# Research: sources/linux/drivers/net/wireless/zydas/Kconfig

## Purpose
This Kconfig file introduces the ZyDAS wireless vendor menu. It lets kernel configuration UIs group ZyDAS device drivers under `WLAN_VENDOR_ZYDAS` and conditionally includes the ZD1211/ZD1211B USB driver options.

## Important APIs/Data Structures
- `config WLAN_VENDOR_ZYDAS` is a boolean vendor selector with prompt `"ZyDAS devices"` and default `y`.
- The `if WLAN_VENDOR_ZYDAS` block gates all nested ZyDAS driver questions.
- `source "drivers/net/wireless/zydas/zd1211rw/Kconfig"` imports the concrete `zd1211rw` driver options.

## Control Flow
Kconfig evaluation first exposes the vendor-level prompt. If `WLAN_VENDOR_ZYDAS` is disabled, the nested `zd1211rw` Kconfig file is skipped and no ZyDAS-specific driver symbols are presented. If it is enabled, Kconfig sources the child file so `ZD1211RW` and `ZD1211RW_DEBUG` can be selected according to their own dependencies.

## Dependencies
- Relies on the parent wireless Kconfig hierarchy to source this vendor file.
- Relies on `drivers/net/wireless/zydas/zd1211rw/Kconfig` existing at the referenced path.
- The vendor symbol itself has no hardware-stack dependency; concrete driver dependencies live in the sourced child file.

## Integration Points
- Controls whether the ZyDAS submenu appears in kernel configuration frontends.
- Feeds the Makefile path indirectly because child symbols such as `CONFIG_ZD1211RW` determine object inclusion.
- Keeps vendor grouping consistent with other wireless vendor directories.

## Risks
- Removing or defaulting the vendor symbol differently changes configurator visibility but not direct build logic.
- A wrong `source` path would hide the actual ZyDAS driver options.
- Because the vendor option defaults to `y`, most users still see child options unless a configuration deliberately disables the vendor group.

## Test/Build Signals
- `menuconfig`/`nconfig` should show a `"ZyDAS devices"` vendor entry.
- With `WLAN_VENDOR_ZYDAS=y`, the ZD1211RW options from the child Kconfig should be visible when their dependencies can be satisfied.
- Build output is affected only after child driver symbols are selected.
