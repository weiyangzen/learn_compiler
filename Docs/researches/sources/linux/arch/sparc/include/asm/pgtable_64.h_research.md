# Research: sources/linux/arch/sparc/include/asm/pgtable_64.h

## Purpose
The SPARC64 page-table contract covering virtual layout constants, TTE encoding, huge-page sizing, and kernel/user mappings.

## Important APIs/Data Structures
- Key macros/constants: `TLBTEMP_BASE`, `TSBMAP_8K_BASE`, `TSBMAP_4M_BASE`, `MODULES_VADDR`, `MODULES_LEN`, `MODULES_END`, `LOW_OBP_ADDRESS`, `HI_OBP_ADDRESS`, and 152 more.
- Exported or inline entry points: `kern_addr_valid`, `mk_pte_io`, `pte_sz_bits`, `BUILD_BUG_ON`, `__pte`, `pfn_pte`, `__pmd`, `pte_modify`, and 40 more.
- Important data structures/types: `page`, `mm_struct`, `seq_file`, `vm_area_struct`, `vm_fault`, `file`.

## Control Flow
This header mainly defines how virtual addresses are split into page-table levels and how entries are encoded. The operational flow is compile-time driven: MM code uses the macros and inline helpers here to build, decode, and validate mappings without knowing the raw SPARC bit layout.

## Dependencies
- Direct includes: `<asm-generic/pgtable-nop4d.h>`, `<linux/compiler.h>`, `<linux/const.h>`, `<asm/types.h>`, `<asm/spitfire.h>`, `<asm/asi.h>`, `<asm/adi.h>`, `<asm/page.h>`, and 3 more.
- Generic-header reuse is part of the contract, so behavior is inherited rather than fully local.
- Several symbols are declarations only, so link-time satisfaction from other SPARC objects is required.

## Integration Points
It is the core contract for SPARC64 MM code, tying together TSB handling, hugepage sizing, TLB operations, VDSO/module virtual layout, and generic page-table walkers.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- Inline assembly and register constraints are a major portability/build risk; small syntax or register-name changes can break the header immediately.
- There is explicit 32-bit versus 64-bit split behavior here, so parity bugs across the two variants are a realistic maintenance risk.
- The file already encodes at least one compile-time invariant, which is a signal that the bit layout is fragile and must stay exact.
- MM-related mistakes here are likely to fail as boot-time hangs, translation faults, or very hard-to-debug data corruption.

## Test/Build Signals
This is a SPARC64 header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it. Because it leans on `asm-generic` infrastructure, generic subsystem compile coverage is part of its effective test surface. The presence of `BUILD_BUG_ON` provides an explicit compile-time invariant check inside the header itself. Early-boot annotations suggest that init-path builds and boot-time smoke coverage matter more than unit-style tests.
