# Research: sources/linux/arch/arc/plat-sim/Makefile

## Purpose
This Makefile includes the ARC simulation platform object in the build.

## Important APIs/data structures
- `obj-y := platform.o` is the only rule.

## Control flow
- If the directory is entered by higher-level ARC Kbuild logic, `platform.o` is always built.

## Dependencies
- Depends on top-level ARC platform selection rather than any symbol defined locally.

## Integration points
- Connects the directory to the simulation machine-description source file.

## Risks
- Minimal local risk; behavior is entirely controlled by outer Kbuild inclusion.

## Test/build signals
- Successful build shows up as `platform.o` in the ARC simulation platform objects.
