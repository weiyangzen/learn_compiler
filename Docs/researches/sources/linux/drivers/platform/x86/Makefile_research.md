# Research: sources/linux/drivers/platform/x86/Makefile

## Purpose
This Makefile maps x86 platform-specific Kconfig symbols to driver objects and vendor subdirectories.

## Important APIs/data structures
The file uses kbuild `obj-$(CONFIG_...)` assignments for each platform driver. In this subset, `obj-$(CONFIG_ACER_WIRELESS) += acer-wireless.o` and `obj-$(CONFIG_ACER_WMI) += acer-wmi.o` are the key mappings. Several vendor directories are included unconditionally through `obj-y += <dir>/`.

## Control flow
During kbuild, enabled Kconfig symbols add their corresponding objects to the build. Directory entries cause recursive descent so subdirectory Makefiles can apply their own symbols. Ordering comments matter for some drivers, such as linking Toshiba ACPI after WMI-related objects.

## Dependencies
The Makefile depends on Kconfig symbols from `drivers/platform/x86/Kconfig` and subdirectory Kconfig files, plus kbuild object naming conventions.

## Integration points
It is the build bridge between the x86 platform menu and compiled drivers. It places Acer, WMI, ASUS, Dell, HP, Intel, Lenovo, Toshiba, and other platform drivers in the same subsystem build.

## Risks
Missing or stale object mappings make enabled Kconfig options produce no code. Incorrect ordering can affect drivers with initialization dependencies. Unconditional directory descent depends on subdirectory Makefiles being properly guarded.

## Test/build signals
Expected signals are `acer-wireless.o` when `CONFIG_ACER_WIRELESS` is enabled and `acer-wmi.o` when `CONFIG_ACER_WMI` is enabled, along with successful recursive builds of selected vendor directories.
