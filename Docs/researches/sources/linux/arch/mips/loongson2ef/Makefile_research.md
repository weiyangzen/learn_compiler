# Research: sources/linux/arch/mips/loongson2ef/Makefile

## Purpose
- Connects Loongson 2E/2F Kconfig selections to the common and board-specific object directories.

## Important APIs/Data Structures
- `obj-$(CONFIG_MACH_LOONGSON2EF) += common/` always pulls in the shared code.
- `obj-$(CONFIG_LEMOTE_FULOONG2E)` and `obj-$(CONFIG_LEMOTE_MACH2F)` add the respective board-family subdirectories.

## Control Flow
- Kbuild includes the common code for all Loongson 2E/2F systems, then links the 2E or 2F family-specific subtree according to the active machine symbol.

## Dependencies
- Depends directly on the Loongson Kconfig machine-choice symbols.

## Integration Points
- This is the build-layer hinge between generic Loongson code and the family-specific board code.

## Risks
- Wrong object selection here links the wrong board support package on top of otherwise-correct common code.

## Test/Build Signals
- Produced object sets and successful board boot are the validation signals.
