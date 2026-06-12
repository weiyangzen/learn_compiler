# Research: sources/linux/arch/riscv/include/asm/cache.h

## Purpose
This header provides memory-management support for the RISC-V Linux port, with its visible interface centered on `dma_get_cache_alignment`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `dma_get_cache_alignment`.
- Notable macros/constants: `_ASM_RISCV_CACHE_H`, `L1_CACHE_SHIFT`, `L1_CACHE_BYTES`, `ARCH_DMA_MINALIGN`, `ARCH_KMALLOC_MINALIGN`, `ARCH_SLAB_MINALIGN`, `dma_get_cache_alignment`.

## Control Flow
This file exposes behavior through helpers such as `dma_get_cache_alignment`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_CACHE_H, ifdef  CONFIG_RISCV_DMA_NONCOHERENT, ifndef  CONFIG_MMU, ifndef  __ASSEMBLER__, ifdef  CONFIG_RISCV_DMA_NONCOHERENT.

## Dependencies
- There are no direct includes in this file, so its dependencies are mostly the preprocessor, build system, and consumers that expect the header name to exist.
- Important build-time gates: `CONFIG_RISCV_DMA_NONCOHERENT`, `CONFIG_MMU`.

## Integration Points
Integration happens through callers of `dma_get_cache_alignment`. In practice this places the file inside the RISC-V memory-management support layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_RISCV_DMA_NONCOHERENT`, `CONFIG_MMU`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `dma_get_cache_alignment`.
- Runtime signal: driver bring-up, cache-maintenance behavior, and ordering-sensitive I/O accesses are where regressions usually surface.
