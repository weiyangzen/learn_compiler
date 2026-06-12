# Research: sources/linux/drivers/video/Makefile

## Purpose
This Makefile maps graphics/video Kconfig symbols to built objects and subdirectories. It is the build-side companion to `drivers/video/Kconfig`.

## Important APIs and Data Structures
Important build entries include `obj-$(CONFIG_APERTURE_HELPERS) += aperture.o`, `obj-$(CONFIG_SCREEN_INFO) += screen_info.o`, `obj-$(CONFIG_STI_CORE) += sticore.o`, `obj-$(CONFIG_VGASTATE) += vgastate.o`, `obj-$(CONFIG_VIDEO) += cmdline.o nomodeset.o`, and `obj-$(CONFIG_HDMI) += hdmi.o`. `screen_info-y` is composed from `screen_info_generic.o` plus `screen_info_pci.o` when `CONFIG_PCI` is enabled.

## Control Flow
Kbuild evaluates symbol-conditioned `obj-*` assignments, always descends into `backlight/` and `fbdev/`, and descends into `console/` and `logo/` only when their controlling symbols are active. Videomode helpers add common timing conversion objects, and OF-specific timing objects are included only under `CONFIG_OF=y`.

## Dependencies
The file depends on Kbuild variable semantics and symbols from the top-level video Kconfig, VT/fb/logo configuration, PCI, OF, and helper symbols such as `CONFIG_VIDEOMODE_HELPERS`.

## Integration Points
It integrates core video helper compilation with the wider driver tree. The unconditional `obj-y += backlight/` and `obj-y += fbdev/` delegate selection to subdirectory Makefiles, so individual drivers still depend on their own Kconfig symbols.

## Risks
Incorrect symbol-to-object mapping can create link errors or omit helper code selected by other subsystems. Conditional OF handling matters because `of_display_timing.o` and `of_videomode.o` depend on Open Firmware APIs.

## Test and Build Signals
Useful signals are successful `make drivers/video/` builds across minimal, allmodconfig, OF-disabled, PCI-disabled, and VT/logo configurations. Kbuild should include `aperture.o` only when `CONFIG_APERTURE_HELPERS` is set and include OF videomode objects only with `CONFIG_OF=y`.
