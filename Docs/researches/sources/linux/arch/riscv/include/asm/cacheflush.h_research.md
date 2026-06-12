# Research: sources/linux/arch/riscv/include/asm/cacheflush.h

## Purpose
This header provides memory-management support for the RISC-V Linux port, with its visible interface centered on `local_flush_icache_all`, `local_flush_icache_range`, `flush_dcache_folio`, `flush_dcache_page`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `local_flush_icache_all`, `local_flush_icache_range`, `flush_dcache_folio`, `flush_dcache_page`, `flush_cache_vmap`, `flush_icache_range`, `riscv_noncoherent_supported`, `riscv_set_dma_cache_alignment`, `flush_icache_all`, `flush_icache_mm`.
- Important data shapes include structs `struct folio`, `struct page`, `struct mm_struct`.
- Notable macros/constants: `_ASM_RISCV_CACHEFLUSH_H`, `PG_dcache_clean`, `flush_dcache_folio`, `ARCH_IMPLEMENTS_FLUSH_DCACHE_PAGE`, `flush_icache_user_page`, `flush_cache_vmap`, `flush_cache_vmap_early`, `flush_icache_all`, `flush_icache_mm`, `flush_icache_range`, `SYS_RISCV_FLUSH_ICACHE_LOCAL`, `SYS_RISCV_FLUSH_ICACHE_ALL`.

## Control Flow
This file exposes behavior through helpers such as `local_flush_icache_all`, `local_flush_icache_range`, `flush_dcache_folio`, `flush_dcache_page`, `flush_cache_vmap`, `flush_icache_range`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_CACHEFLUSH_H, ifdef  CONFIG_64BIT, ifndef  CONFIG_SMP, ifdef  CONFIG_RISCV_DMA_NONCOHERENT.

## Dependencies
- Direct includes: `linux/mm.h`, `asm-generic/cacheflush.h`.
- Important build-time gates: `CONFIG_64BIT`, `CONFIG_SMP`, `CONFIG_RISCV_DMA_NONCOHERENT`.

## Integration Points
Integration happens through callers of `local_flush_icache_all`, `local_flush_icache_range`, `flush_dcache_folio`, `flush_dcache_page`, `flush_cache_vmap`; neighbor headers such as `linux/mm.h`, `asm-generic/cacheflush.h`; type contracts like `struct folio`, `struct page`, `struct mm_struct`. In practice this places the file inside the RISC-V memory-management support layer.

## Risks
- Inline assembly is a primary risk area because incorrect constraints, missing clobbers, or wrong ordering semantics can fail without obvious source-level symptoms.
- Explicit 32-bit versus 64-bit splits create an ABI-width regression risk when types, encodings, or pointer-sized constants change.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_64BIT`, `CONFIG_SMP`, `CONFIG_RISCV_DMA_NONCOHERENT`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `local_flush_icache_all`, `local_flush_icache_range`, `flush_dcache_folio`, `flush_dcache_page`, `flush_cache_vmap`, `flush_icache_range`.
- Toolchain signal: the assembler and compiler must both accept the embedded RISC-V instructions, operands, and feature-gated sequences.
- Runtime signal: driver bring-up, cache-maintenance behavior, and ordering-sensitive I/O accesses are where regressions usually surface.
