# Research: sources/linux/arch/mips/loongson32/Kconfig

## Purpose
- Introduces the Loongson32 built-in-DTB configuration knob.

## Important APIs/Data Structures
- Config symbol `BUILTIN_DTB_NAME` stores the DTS base name used to locate a built-in Loongson32 device tree source.

## Control Flow
- Kconfig only exposes the string when `BUILTIN_DTB` is enabled and otherwise contributes no runtime logic.

## Dependencies
- Tied to the generic MIPS built-in DTB mechanism and the Loongson DTS directory layout.

## Integration Points
- The selected value influences which DTB gets linked into kernels built for Loongson32 platforms.

## Risks
- A typo compiles cleanly but points the build system at a non-existent or wrong DTS base name.

## Test/Build Signals
- Validation is a successful Kconfig save and a kernel build that links the intended DTB artifact.
