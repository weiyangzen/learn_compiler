# Research: sources/linux/drivers/video/backlight/Makefile

## Purpose
This Makefile maps LCD and backlight Kconfig symbols to object files in `drivers/video/backlight`. It is the build manifest for the class core and individual hardware drivers.

## Important APIs and Data Structures
The file contains `obj-$(CONFIG_...) += ...o` mappings. Relevant entries include `CONFIG_LCD_AMS369FG06 += ams369fg06.o`, `CONFIG_BACKLIGHT_CLASS_DEVICE += backlight.o`, `CONFIG_BACKLIGHT_88PM860X += 88pm860x_bl.o`, `CONFIG_BACKLIGHT_AAT2870 += aat2870_bl.o`, `CONFIG_BACKLIGHT_ADP5520 += adp5520_bl.o`, `CONFIG_BACKLIGHT_ADP8860 += adp8860_bl.o`, `CONFIG_BACKLIGHT_ADP8870 += adp8870_bl.o`, `CONFIG_BACKLIGHT_APPLE += apple_bl.o`, `CONFIG_BACKLIGHT_APPLE_DWI += apple_dwi_bl.o`, `CONFIG_BACKLIGHT_AS3711 += as3711_bl.o`, `CONFIG_BACKLIGHT_AW99706 += aw99706.o`, `CONFIG_BACKLIGHT_BD6107 += bd6107.o`, and `CONFIG_BACKLIGHT_ARCXCNN += arcxcnn_bl.o`.

## Control Flow
Kbuild evaluates each configuration symbol and includes the corresponding object in the built-in or module target. The class object `backlight.o` is built only when the core class symbol is enabled; hardware drivers are independent object mappings but their visibility is governed by Kconfig.

## Dependencies
The Makefile depends on symbols from `drivers/video/backlight/Kconfig` and standard Kbuild handling of tristate `obj-*` values. It also relies on source filenames matching object names.

## Integration Points
It integrates the backlight subsystem into the parent `drivers/video/Makefile`, which always descends into this directory. Module names and built-in inclusion are determined by this mapping.

## Risks
Typos or stale mappings break builds when a Kconfig symbol is enabled. The line for `CONFIG_BACKLIGHT_ARCXCNN` contains extra whitespace before `+=`, which Kbuild tolerates but is visually inconsistent. Removing `backlight.o` from the class mapping would break all drivers using the exported class API.

## Test and Build Signals
Signals include successful allmodconfig and targeted builds for each listed symbol, generated modules matching expected names, and no orphaned Kconfig entries without Makefile objects.
