# Research: sources/linux/drivers/net/wireless/zydas/zd1211rw/Makefile

## Purpose
This Makefile defines the object composition and debug compile flag for the ZD1211RW USB wireless driver. It turns the selected Kconfig symbol into the final `zd1211rw.o` built-in object or module.

## Important APIs/Data Structures
- `obj-$(CONFIG_ZD1211RW) += zd1211rw.o` declares the driver aggregate object.
- `zd1211rw-objs` lists the component objects: `zd_chip.o`, `zd_mac.o`, RF backends `zd_rf_al2230.o`, `zd_rf_rf2959.o`, `zd_rf_al7230b.o`, `zd_rf_uw2453.o`, common `zd_rf.o`, and USB transport `zd_usb.o`.
- `ccflags-$(CONFIG_ZD1211RW_DEBUG) := -DDEBUG` injects debug compilation when the debug Kconfig option is enabled.

## Control Flow
kbuild evaluates the parent directory rule first, then this Makefile. If `CONFIG_ZD1211RW` is enabled, it compiles each component object and links them into `zd1211rw.o`. The final artifact is either built into the kernel or emitted as a module according to the tristate value. If debug is enabled, all objects in this Makefile's scope are compiled with `DEBUG` defined.

## Dependencies
- Depends on `CONFIG_ZD1211RW` from the sibling Kconfig file.
- Depends on all listed C sources existing in the same directory.
- The driver source files depend on the USB, mac80211, and firmware-loader APIs selected or required by Kconfig.

## Integration Points
- The aggregate object is included by `drivers/net/wireless/zydas/Makefile`.
- The object split reflects driver subsystems: chip control, mac80211 integration, RF implementations, common RF handling, and USB I/O.
- Debug behavior integrates with source-level `DEBUG` conditionals and kernel debug-print macros.

## Risks
- Missing a component object can produce link errors or subtler runtime loss of support for a radio frontend.
- Adding a new RF backend or shared source requires updating `zd1211rw-objs`; Kconfig alone is not enough.
- `ccflags-$(CONFIG_ZD1211RW_DEBUG)` affects every object in this directory build, so debug-only code paths must remain compile-clean across all components.

## Test/Build Signals
- `make M=drivers/net/wireless/zydas/zd1211rw` with `CONFIG_ZD1211RW=m` should compile all listed objects and link `zd1211rw.ko`.
- Link errors about unresolved `zd_*` symbols usually indicate object-list drift.
- Building with `CONFIG_ZD1211RW_DEBUG=y` should show `-DDEBUG` in verbose kbuild output.
