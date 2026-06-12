# Research: sources/linux/arch/sparc/include/asm/pgtable_32.h

## Purpose
The full SPARC32 page-table layout, address-space constants, PTE/PMD/PGD encoding rules, and paging entry points.

## Important APIs/Data Structures
- Key macros/constants: `PMD_SHIFT`, `PMD_SIZE`, `PMD_MASK`, `PMD_ALIGN`, `PGDIR_SHIFT`, `PGDIR_SIZE`, `PGDIR_MASK`, `PGDIR_ALIGN`, and 37 more.
- Exported or inline entry points: `load_mmu`, `calc_highpages`, `bootmem_init`, `paging_init`, `srmmu_swap`, `BUG`, `pfn_to_page`, `pte_val`, and 11 more.
- Important data structures/types: `vm_area_struct`, `page`, `mm_struct`, `seq_file`.

## Control Flow
This header mainly defines how virtual addresses are split into page-table levels and how entries are encoded. The operational flow is compile-time driven: MM code uses the macros and inline helpers here to build, decode, and validate mappings without knowing the raw SPARC bit layout.

## Dependencies
- Direct includes: `<linux/const.h>`, `<asm-generic/pgtable-nopud.h>`, `<linux/spinlock.h>`, `<linux/mm_types.h>`, `<asm/types.h>`, `<asm/pgtsrmmu.h>`, `<asm/vaddrs.h>`, `<asm/oplib.h>`, and 1 more.
- Generic-header reuse is part of the contract, so behavior is inherited rather than fully local.
- Several symbols are declarations only, so link-time satisfaction from other SPARC objects is required.

## Integration Points
It is consumed by nearly all SPARC32 MM code: boot-time paging setup, fault handling, cache/TLB code, and generic MM helpers compiled against arch page-table ops.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- Inline assembly and register constraints are a major portability/build risk; small syntax or register-name changes can break the header immediately.
- There is explicit 32-bit versus 64-bit split behavior here, so parity bugs across the two variants are a realistic maintenance risk.
- MM-related mistakes here are likely to fail as boot-time hangs, translation faults, or very hard-to-debug data corruption.

## Test/Build Signals
This is a SPARC32 header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it. Because it leans on `asm-generic` infrastructure, generic subsystem compile coverage is part of its effective test surface. Early-boot annotations suggest that init-path builds and boot-time smoke coverage matter more than unit-style tests.
