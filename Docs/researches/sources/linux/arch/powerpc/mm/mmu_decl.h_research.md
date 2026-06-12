# Research: sources/linux/arch/powerpc/mm/mmu_decl.h

## Purpose
Declares cross-file MMU interfaces and small architecture-specific inline helpers shared across PowerPC MM sources.

## Important APIs and Data Structures
- Declares hardware mapping hooks such as `MMU_init_hw()`, `mmu_mapin_ram()`, `map_mem_in_cams()`, `kaslr_early_init()`, `v_block_mapped()`, `p_block_mapped()`, `mmu_mark_initmem_nx()`, `mmu_mark_rodata_ro()`, and `hash__kernel_map_pages()`.
- Defines inline TLB invalidation helpers for nohash 8xx and declaration fallbacks for other nohash variants (`_tlbil_all`, `_tlbil_pid`, `_tlbil_va`, `_tlbivax_bcast`).
- Exposes globals like `__max_low_memory`, `total_memory`, `total_lowmem`, `memstart_addr`, and `lowmem_end_addr`, plus the e500 `struct tlbcam`/`TLBCAM[]` declarations.

## Control Flow
As a header, it contains no runtime flow of its own, but it encodes compile-time routing: many functions are only declared for specific MMU families, while inline fallbacks become no-ops or `BUG()` stubs when the capability is absent. These conditionals drive which source files must provide concrete implementations.

## Dependencies
Depends on PowerPC MMU and tracing headers plus generic `linux/mm.h`. Its macros are tightly coupled to configuration symbols such as `CONFIG_PPC_MMU_NOHASH`, `CONFIG_PPC_8xx`, `CONFIG_PPC_E500`, and `CONFIG_RANDOMIZE_BASE`.

## Integration Points
Nearly every file in `arch/powerpc/mm` includes this header to discover subarchitecture hooks and shared globals. It is the contract surface that lets generic memory code call into hash/nohash/BookE-specific implementations without direct coupling.

## Risks
Because this header provides configuration-conditioned declarations and inline behavior, mismatches between declarations and implementations are easy to introduce during refactors. The inline TLB helpers also encode real behavior on some configurations, so they are not just passive prototypes.

## Test and Build Signals
Build correctness is the main signal: missing or duplicate implementations would fail at compile or link time. The header also embeds `BUG()` fallbacks that turn misuse of unavailable broadcast invalidation helpers into obvious failures.
