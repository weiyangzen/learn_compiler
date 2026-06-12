# Research: sources/linux/arch/powerpc/kexec/Makefile

## Purpose
This Makefile controls which PowerPC kexec and crash-dump objects are built and applies instrumentation/sanitizer exclusions to especially sensitive files.

## Important APIs/Data Structures
- `obj-y` selects `core.o`, `core_$(BITS).o`, and `ranges.o`.
- Conditional objects add relocation support, file-based kexec loaders, vmcore info, and crash dump handling.
- Instrumentation toggles disable GCOV, KCOV, UBSAN, and KASAN on selected low-level objects.

## Control Flow
At build time, Kbuild expands the conditional object lists based on architecture bitness and kexec/crash configuration, then honors the per-object instrumentation exclusions.

## Dependencies
- Relies on `$(BITS)` and `CONFIG_*` settings from the architecture build.
- Connects the generic kexec build with PowerPC-specific implementation files.

## Integration Points
- Determines which source files in `arch/powerpc/kexec/` actually participate in a given kernel build.
- The sanitizer exclusions reflect low-level execution paths where compiler instrumentation would be unsafe.

## Risks
- Removing the exclusions can break kexec paths in ways that only appear during reboot/crash transitions.
- Build composition differs across 32/64-bit and feature configurations, so missing object regressions may only show up on a subset.

## Test/Build Signals
- Primary signal is correct object inclusion and clean build under the relevant configs.
- Runtime signals come from working normal kexec, kexec_file_load, and crash dump flows.
