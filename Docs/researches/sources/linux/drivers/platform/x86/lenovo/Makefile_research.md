# Research: sources/linux/drivers/platform/x86/lenovo/Makefile

## Purpose
This Makefile maps Lenovo platform/x86 Kconfig symbols to direct driver objects and generated `lenovo-*` module targets.

## Important APIs/data structures
Direct objects are `ideapad-laptop.o`, `think-lmi.o`, and `thinkpad_acpi.o`. `lenovo-target-*` variables collect WMI and Yoga helper sources, and `LENOVO_OBJ_TARGET` converts a source basename into `lenovo-<name>.o` module naming.

## Control flow
Kbuild first adds the direct objects based on their configs. It then fills `lenovo-target-y` and `lenovo-target-m`, iterates over each basename, assigns `lenovo-<target>-y := <target>.o`, and adds the generated object with the right built-in/module state.

## Dependencies
The file depends on Lenovo Kconfig symbols and the corresponding C sources in the same directory.

## Integration points
It ensures helper modules use a `lenovo-` prefix even when the source basename is generic, such as `wmi-camera.c` becoming `lenovo-wmi-camera.o`.

## Risks
The macro-based naming is compact but requires new helper sources to be added to the correct `lenovo-target-*` variable. Direct modules and generated-prefixed modules follow different naming paths.

## Test/build signals
Expected outputs include `ideapad-laptop.o`, `think-lmi.o`, `thinkpad_acpi.o`, and generated modules such as `lenovo-wmi-camera.o` when their symbols are enabled.
