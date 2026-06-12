# Research: sources/linux/arch/riscv/mm/pmem.c

## Purpose
This file supplies the RISC-V persistent-memory cache-maintenance hooks used by libnvdimm and other pmem consumers. It abstracts over standard cache block management operations and optional nonstandard platform cache hooks.

## Important APIs/Data Structures
The public API is just two exported functions: `arch_wb_cache_pmem()` for writeback and `arch_invalidate_pmem()` for invalidation. The main data dependency is `noncoherent_cache_ops`, whose `wback` and `inv` callbacks are used when `CONFIG_RISCV_NONSTANDARD_CACHE_OPS` is enabled.

## Control Flow
Each function first checks whether a nonstandard noncoherent-cache implementation has supplied an architecture callback. If so, it converts the virtual address to a physical address and delegates. Otherwise it emits the standard alternative cache-management operation through `ALT_CMO_OP`, using `CLEAN` or `INVAL` and `riscv_cbom_block_size`.

## Dependencies
The file depends on libnvdimm's architecture hook declarations, RISC-V cacheflush support, DMA noncoherent support, and the optional nonstandard cache-ops framework. The fallback path assumes hardware support for the alternative CMO sequence selected by `ALT_CMO_OP`.

## Integration Points
This is a narrow architecture integration layer between persistent-memory subsystems and RISC-V cache management. It lets generic pmem code ask the architecture to push or invalidate cachelines for durability and coherency without knowing whether the platform uses standardized or vendor-specific operations.

## Risks
The correctness risk is entirely in cache coherency and durability: choosing the wrong backend or block size can leave dirty data unflushed or stale data visible. The nonstandard callback path also depends on `virt_to_phys()` being valid for the supplied pmem mapping.

## Test/Build Signals
The behavior changes under `CONFIG_RISCV_NONSTANDARD_CACHE_OPS`. The functions are exported with `EXPORT_SYMBOL_GPL`, which is the build-time signal that external pmem-related code consumes them. Runtime validation comes from pmem persistence/coherency tests and successful operation on both standard and vendor-specific cache-management platforms.
