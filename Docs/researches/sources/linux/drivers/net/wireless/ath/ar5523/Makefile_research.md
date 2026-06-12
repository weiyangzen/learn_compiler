# Research: sources/linux/drivers/net/wireless/ath/ar5523/Makefile

## Purpose
This Makefile builds the AR5523 driver object when its Kconfig symbol is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_AR5523) := ar5523.o` maps the `CONFIG_AR5523` tristate to the single driver translation unit.

## Control Flow
There is no runtime flow. Kbuild emits `ar5523.o` into the built-in image or module according to the value of `CONFIG_AR5523`.

## Dependencies
- Depends on `CONFIG_AR5523`, which is defined in `ar5523/Kconfig`.
- The resulting object depends on kernel USB, firmware loader, and mac80211 symbols through `ar5523.c`.

## Integration Points
- Reached from the parent `ath/Makefile` via `obj-$(CONFIG_AR5523) += ar5523/`.
- Produces the object containing the USB device table and `module_usb_driver()` registration.

## Risks
- Because the driver is a single object, any missing dependency in Kconfig surfaces as an unresolved symbol at link/modpost time.
- Adding additional source files requires updating this Makefile or they will not build.

## Test/Build Signals
- `CONFIG_AR5523=m` should produce an `ar5523` module.
- `CONFIG_AR5523=y` should link the object into the kernel wireless driver tree.
