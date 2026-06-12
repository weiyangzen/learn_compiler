# Research: sources/linux/arch/sparc/power/Makefile

## Purpose
Adds the SPARC hibernation support objects to the build when hibernation is enabled.

## Important APIs/Data Structures
- Kbuild selection: `hibernate.o` and `hibernate_asm.o` under `CONFIG_HIBERNATION`.

## Control Flow
- The file is declarative: if the config symbol is set, both the C and assembly halves of the hibernation implementation are linked.

## Dependencies
- Depends on `CONFIG_HIBERNATION`.

## Integration Points
- Connects the SPARC64 hibernation restore and CPU-state code to the power-management build.

## Risks
- Omitting either object would leave the architecture suspend or resume path incomplete.

## Test/Build Signals
- Build signal is presence of the two hibernation objects in a SPARC kernel with hibernation support enabled.
