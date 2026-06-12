# Research: sources/linux/arch/mips/fw/arc/Makefile

## Purpose
- Defines which ARC PROM helper objects are compiled into the MIPS firmware library, with configuration-dependent subsets for command-line-only, memory, console, and PROM library support.

## Important APIs and Data Structures
- `lib-y` and `lib-$(CONFIG_...)` determine the object list.
- `CONFIG_ARC_CMDLINE_ONLY` reduces the base library to `cmdline.o`; otherwise additional environment, file, identification, initialization, and misc helpers are included.

## Control Flow
- Kbuild conditionals choose between a minimal command-line-only library and a fuller ARC PROM library.
- Optional objects for memory, console, and promlib support are appended based on dedicated config symbols.

## Dependencies
- Depends on ARC firmware support Kconfig symbols and the referenced source files in the same subtree.

## Integration Points
- Shapes the firmware helper library linked into MIPS kernels that support ARC PROM environments.

## Risks
- Configuration combinations can intentionally omit functionality, so callers must match the enabled object set.

## Test/Build Signals
- Build-time signal is the presence or absence of ARC helper objects according to the selected configuration.
