# Research: sources/linux/arch/mips/econet/Makefile

## Purpose
- Builds the single EcoNet platform initialization source file.

## Important APIs and Data Structures
- Uses `obj-y := init.o`.

## Control Flow
- Always includes `init.o` when the EcoNet architecture subtree is built.

## Dependencies
- Depends on Kbuild and `init.c`.

## Integration Points
- Defines the minimal compilation boundary for EcoNet support.

## Risks
- Any additional EcoNet platform files would need to be added manually here.

## Test/Build Signals
- Build signal is the presence of `init.o` in the linked architecture objects.
