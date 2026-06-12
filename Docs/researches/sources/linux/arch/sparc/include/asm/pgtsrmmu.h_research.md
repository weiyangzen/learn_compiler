# Research: sources/linux/arch/sparc/include/asm/pgtsrmmu.h

## Purpose
Low-level SRMMU table geometry and MMU register access helpers for the SPARC32 SRMMU implementation.

## Important APIs/Data Structures
- Key macros/constants: `SRMMU_MAX_CONTEXTS`, `SRMMU_PTE_TABLE_SIZE`, `SRMMU_PMD_TABLE_SIZE`, `SRMMU_PGD_TABLE_SIZE`, `SRMMU_ET_MASK`, `SRMMU_ET_INVALID`, `SRMMU_ET_PTD`, `SRMMU_ET_PTE`, and 33 more.
- Exported or inline entry points: `srmmu_get_mmureg`, `srmmu_set_mmureg`, `srmmu_set_ctable_ptr`, `srmmu_set_context`, `srmmu_get_context`, `srmmu_get_fstatus`, `srmmu_get_faddr`.

## Control Flow
This header mainly defines how virtual addresses are split into page-table levels and how entries are encoded. The operational flow is compile-time driven: MM code uses the macros and inline helpers here to build, decode, and validate mappings without knowing the raw SPARC bit layout.

## Dependencies
- Direct includes: `<asm/page.h>`, `<asm/thread_info.h>	/* TI_UWINMASK for WINDOW_FLUSH */`.
- Several symbols are declarations only, so link-time satisfaction from other SPARC objects is required.

## Integration Points
It integrates directly with SRMMU register access, context switching, and low-level fault/cache code on SPARC32 systems.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- Inline assembly and register constraints are a major portability/build risk; small syntax or register-name changes can break the header immediately.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
