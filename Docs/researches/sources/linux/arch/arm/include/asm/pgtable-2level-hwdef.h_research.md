# Research: sources/linux/arch/arm/include/asm/pgtable-2level-hwdef.h

## Purpose
Hardware page table definitions. - extended small page/tiny page

## Important APIs/Data Structures
- This header is primarily declarative; consumers mostly use macros, enums, typedefs, or struct layout rather than calling functions declared directly here.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `_ASM_PGTABLE_2LEVEL_HWDEF_H`, `PMD_TYPE_MASK`, `PMD_TYPE_FAULT`, `PMD_TYPE_TABLE`, `PMD_TYPE_SECT`, `PMD_PXNTABLE`, `PMD_BIT4`, `PMD_DOMAIN`, and 48 more.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- The header itself has little runtime logic; downstream code supplies the control flow using the constants and declarations defined here.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.

## Integration Points
- Integration sits in the ARM memory-management pipeline, from early page-table construction through runtime mapping, fault, and cache-maintenance paths.

## Risks
- The contract is tightly coupled to hardware-defined bit layouts, so stale constants or mismatched register programming can fail silently.

## Test/Build Signals
- Header guard `_ASM_PGTABLE_2LEVEL_HWDEF_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
