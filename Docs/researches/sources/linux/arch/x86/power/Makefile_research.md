# Research: sources/linux/arch/x86/power/Makefile

## Purpose
This Makefile assembles x86 suspend/hibernate support objects and applies special compiler-flag handling to the CPU state restore file.

## Important APIs/Data Structures
- `CFLAGS_cpu.o := -fno-stack-protector` and `CFLAGS_REMOVE_cpu.o := $(CC_FLAGS_LTO)` protect `__restore_processor_state()` from instrumentation that would be unsafe in resume paths.
- `obj-$(CONFIG_PM_SLEEP) += cpu.o` selects generic CPU suspend helpers.
- `obj-$(CONFIG_HIBERNATION) += hibernate_$(BITS).o hibernate_asm_$(BITS).o hibernate.o` selects bitness-specific and common hibernation code.

## Control Flow
- Kbuild applies the flag overrides to `cpu.o` and links the sleep/hibernate objects according to configuration and architecture bitness.

## Dependencies
- Depends on x86 sleep/hibernate configuration symbols and architecture bitness.

## Integration Points
- Build-time coordination point for all x86 suspend/hibernate source files in this subset.

## Risks
- The compiler-flag exceptions are important: stack protector or LTO in the wrong place can break fragile resume code.

## Test/Build Signals
- Successful build with the intended compiler flags is the main signal.
