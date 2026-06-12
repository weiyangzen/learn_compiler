# Research: sources/linux/arch/x86/platform/iris/Makefile

## Purpose
This Makefile enables Eurobraille Iris poweroff support for 32-bit x86 builds.

## Important APIs/Data Structures
- `obj-$(CONFIG_X86_32_IRIS) += iris.o` is the only rule and selects the implementation file.

## Control Flow
- Kbuild includes `iris.o` when the Iris platform symbol is enabled.

## Dependencies
- Depends on a 32-bit-only platform option and platform-driver support.

## Integration Points
- Build-time selector for `iris.c`.

## Risks
- None in the Makefile itself; correctness lives in the implementation and configuration choice.

## Test/Build Signals
- Build inclusion with `CONFIG_X86_32_IRIS` is the primary signal.
