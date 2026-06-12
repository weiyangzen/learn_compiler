# Research: sources/linux/arch/x86/platform/ts5500/Makefile

## Purpose
This Makefile enables Technologic Systems TS-5500 platform support in the x86 platform tree.

## Important APIs/Data Structures
- `obj-$(CONFIG_TS5500) += ts5500.o` is the single build rule.

## Control Flow
- Kbuild links `ts5500.o` when the corresponding platform symbol is enabled.

## Dependencies
- Depends on `CONFIG_TS5500`.

## Integration Points
- Build-time selector for `ts5500.c`.

## Risks
- None in the Makefile itself.

## Test/Build Signals
- Build inclusion is the main signal.
