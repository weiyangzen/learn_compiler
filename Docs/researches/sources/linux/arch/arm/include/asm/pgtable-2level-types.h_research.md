# Research: sources/linux/arch/arm/include/asm/pgtable-2level-types.h

## Purpose
Defines ARM-specific constants, types, and helper interfaces for pgtable 2level types.

## Important APIs/Data Structures
- This header is primarily declarative; consumers mostly use macros, enums, typedefs, or struct layout rather than calling functions declared directly here.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `_ASM_PGTABLE_2LEVEL_TYPES_H`, `pte_val`, `pmd_val`, `pgd_val`, `pgprot_val`, `__pte`, `__pmd`, `__pgprot`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- The header itself has little runtime logic; downstream code supplies the control flow using the constants and declarations defined here.

## Dependencies
- Direct includes are `asm/types.h`.

## Integration Points
- Integration sits in the ARM memory-management pipeline, from early page-table construction through runtime mapping, fault, and cache-maintenance paths.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `_ASM_PGTABLE_2LEVEL_TYPES_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
