# Research: sources/linux/arch/arc/include/asm/pgtable-levels.h

## Purpose
Defines ARC page-table geometry across 2-, 3-, and 4-level configurations and provides the folded helper macros generic MM expects.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
Compile-time `CONFIG_PGTABLE_LEVELS`, page size, and huge-page options choose shifts and pointer counts. The remainder of the file maps those layout decisions into `pgd/p4d/pud/pmd/pte` predicates and constructors.

## Dependencies
- Includes: <asm-generic/pgtable-nop4d.h>, <asm-generic/pgtable-nopud.h>, <asm-generic/pgtable-nopmd.h>

## Integration Points
Sits between generic Linux page-table code and ARC-specific bit definitions. Other ARC MM headers include it before constructing mappings or walking tables.

## Risks
A wrong shift or fold macro corrupts address translation globally. Mixed 2-level and folded-3-level semantics are easy to misuse because the same `pmd_*` names mean different backing levels.

## Test/Build Signals
Compile-time only, but exercised by all MMU-enabled kernels and especially by huge-page or non-default level-count builds.
