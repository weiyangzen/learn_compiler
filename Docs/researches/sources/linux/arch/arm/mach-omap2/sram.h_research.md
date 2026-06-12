# Research: sources/linux/arch/arm/mach-omap2/sram.h

## Purpose
Declaration header for the OMAP SRAM execution environment. It exposes the callable SRAM entry points, symbol sizes for copied assembly routines, and base physical-address constants used by the low-level power/clock code.

## Important APIs/Data Structures
Notable callable symbols: `omap2_set_prcm`, `omap3_sram_restore_context`, `omap_sram_init`, `omap_sram_push`, `omap_push_sram_idle`.
Notable constants/macros: `OMAP2_SRAM_PA`, `OMAP3_SRAM_PA`.

## Control Flow
This header has no direct runtime path. Its control impact comes from the declarations and constants it exports to sibling C/assembly files, so drift between this contract and its consumers would surface at compile time or as low-level hardware misconfiguration.

## Dependencies
Few explicit include dependencies; the file is mostly standalone declarations/data.

## Integration Points
Consumers are sibling machine files that include this header for constants, prototypes, or exported static-data declarations.

## Risks
No special algorithmic risk stands out, but this machine-layer code still has high blast radius because it runs during boot and hardware bring-up.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`); contains explicit compile-time feature guards; compile validation mainly comes from inclusion by sibling sources rather than dedicated tests.
