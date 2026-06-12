# Research: sources/linux/arch/arc/plat-hsdk/Makefile

## Purpose
This Makefile always includes the HSDK platform object in the ARC platform directory build.

## Important APIs/data structures
- `obj-y := platform.o` is the full build rule.

## Control flow
- Kbuild unconditionally adds `platform.o` for this directory once the directory itself is in scope from higher-level ARC build logic.

## Dependencies
- Depends indirectly on whatever top-level ARM/ARC platform selection pulls this directory into the build.

## Integration points
- Bridges directory inclusion and the actual HSDK machine-description implementation.

## Risks
- The file itself is trivial; the only real risk is inclusion ordering or higher-level Kbuild changes that stop this directory from being entered.

## Test/build signals
- Presence of `platform.o` in the built-in ARC objects is the primary build signal.
