# Research: sources/linux/drivers/input/keyboard/Makefile

## Purpose
This file maps keyboard-driver Kconfig symbols to object files for the kernel build system. It is the build inclusion layer for the keyboard input driver directory.

## Important APIs and Data Structures
- `obj-$(CONFIG_KEYBOARD_ADC) += adc-keys.o` builds the ADC ladder button driver.
- `obj-$(CONFIG_KEYBOARD_ADP5520) += adp5520-keys.o`, `obj-$(CONFIG_KEYBOARD_ADP5585) += adp5585-keys.o`, and `obj-$(CONFIG_KEYBOARD_ADP5588) += adp5588-keys.o` build Analog Devices keypad drivers.
- `obj-$(CONFIG_KEYBOARD_AMIGA) += amikbd.o` builds the Amiga keyboard driver.
- The file uses standard Kbuild `obj-y`/`obj-m` expansion through `obj-$(CONFIG_...)`.

## Control Flow
Kbuild evaluates each `obj-$(CONFIG_KEYBOARD_*)` expression after Kconfig resolves symbols. A `y` value links the object into the built-in kernel; an `m` value builds it as a module; unset symbols omit the object. Ordering is the order listed in the Makefile.

## Dependencies
The file depends on Kbuild semantics and symbol definitions from `Kconfig`. It does not encode subsystem dependencies itself; those are expected to be correct in Kconfig and source includes.

## Integration Points
This Makefile is the direct bridge between keyboard Kconfig entries and source compilation. It must stay synchronized with source filenames, module names documented in Kconfig help text, and driver registration macros inside each C file.

## Risks
Renaming a source file or Kconfig symbol without updating this file breaks builds. Adding a Kconfig entry without a matching object prevents the driver from compiling. Object ordering rarely matters here, but malformed entries can affect broad keyboard-driver build coverage.

## Test and Build Signals
Good signals are targeted builds with each listed `CONFIG_KEYBOARD_*` set to `y` and `m`, plus `make drivers/input/keyboard/` coverage. `modules.order` and built object paths should include exactly the expected `.o` files for selected symbols.
