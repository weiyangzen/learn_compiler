# Research: sources/linux/arch/loongarch/power/Makefile

## Purpose
This Makefile selects LoongArch power-management support objects for common platform hooks, suspend, and hibernation.

## Important APIs/data structures
- `obj-y += platform.o`
- `obj-$(CONFIG_SUSPEND) += suspend.o suspend_asm.o`
- `obj-$(CONFIG_HIBERNATION) += hibernate.o hibernate_asm.o`

## Control flow
- `platform.o` is always built.
- Suspend and hibernation objects are added only when their respective config options are enabled.

## Dependencies
- Linux Kbuild configuration variables.
- The matching C and assembly source files in this directory.

## Integration points
- Connects LoongArch power-management glue into the architecture build depending on PM features.

## Risks
- Minimal file; main risk is configuration combinations that omit needed PM support.

## Test/build signals
- Build signal: object inclusion tracks `CONFIG_SUSPEND` and `CONFIG_HIBERNATION`.
