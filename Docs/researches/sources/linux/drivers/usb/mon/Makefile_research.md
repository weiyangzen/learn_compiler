# Research: sources/linux/drivers/usb/mon/Makefile

## Purpose
This Makefile describes how the USB monitor subsystem is built.

## Important APIs and Data Structures
`usbmon-y` aggregates `mon_main.o`, `mon_stat.o`, `mon_text.o`, and `mon_bin.o` into a single composite object. `obj-$(CONFIG_USB_MON) += usbmon.o` ties that composite object to the Kconfig option.

## Control Flow
Kbuild compiles the four implementation files and links them into `usbmon.o` when `CONFIG_USB_MON` is enabled. The final result is either built into the kernel or emitted as the `usbmon.ko` module depending on the tristate setting.

## Dependencies
The Makefile depends on the Kbuild composite-object convention and the `CONFIG_USB_MON` symbol defined in the sibling Kconfig file.

## Integration Points
The object list mirrors the subsystem split: `mon_main` owns USB core registration and bus dispatch, `mon_stat` provides debug statistics, `mon_text` provides debugfs text readers, and `mon_bin` provides the binary character-device ABI.

## Risks
The Makefile must keep all frontend objects in one module because they share `mon_bus`, reader registration, and lifecycle state. Omitting one implementation file would break exported file operations or init/exit calls referenced by `mon_main.c`.

## Test and Build Signals
Expected build output is a single `usbmon` module or built-in object containing all four source objects. Link-time success confirms that `mon_text_init()`, `mon_bin_init()`, `mon_fops_stat`, and shared monitor symbols resolve within the composite object.
