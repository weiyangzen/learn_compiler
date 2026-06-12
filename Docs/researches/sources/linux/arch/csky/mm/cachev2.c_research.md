# Research: sources/linux/arch/csky/mm/cachev2.c

## Purpose
This implementation file provides the cachev2.c architecture-specific runtime logic for sources/linux/arch/csky/mm. The visible entry points center on `local_icache_inv_all`, `icache_inv_range`, `DEFINE_SPINLOCK`, `cache_op_line`, and `local_icache_inv_range` and the file uses local macros such as `INS_CACHE`, `DATA_CACHE`, `CACHE_INV`, and `CACHE_CLR` to translate Linux core hooks into target-specific behavior.

## Important APIs/Data Structures
Primary callable surface: `local_icache_inv_all`, `icache_inv_range`, `DEFINE_SPINLOCK`, `cache_op_line`, `local_icache_inv_range`, `dcache_wb_line`, `dcache_wb_range`, `cache_wbinv_range`, `EXPORT_SYMBOL`, and `dma_wbinv_range`. Important types or declarations: `struct cache_range`. Important constants/macros: `INS_CACHE`, `DATA_CACHE`, `CACHE_INV`, `CACHE_CLR`, and `CACHE_OMS`. Direct dependencies exposed in the file include `linux/spinlock.h`, `linux/smp.h`, `linux/mm.h`, `asm/cache.h`, and `asm/barrier.h`.

## Control Flow
Control flow is organized around helper-to-entry-point progression: file-local logic prepares architecture state, then externally reachable routines such as `local_icache_inv_all`, `icache_inv_range`, `DEFINE_SPINLOCK`, `cache_op_line`, and `local_icache_inv_range` validate inputs, invoke lower-level kernel primitives, and finish by updating CPU, tracing, or MM-visible state.

## Dependencies
Header-level dependencies: `linux/spinlock.h`, `linux/smp.h`, `linux/mm.h`, `asm/cache.h`, and `asm/barrier.h`. Conditional behavior is gated by `CONFIG_CPU_HAS_ICACHE_INS`.

## Integration Points
`sources/linux/arch/csky/mm/cachev2.c` integrates upward with generic kernel subsystems through exported routines such as `local_icache_inv_all`, `icache_inv_range`, `DEFINE_SPINLOCK`, `cache_op_line`, `local_icache_inv_range`, and `dcache_wb_line` and downward with architecture support from `linux/spinlock.h`, `linux/smp.h`, `linux/mm.h`, `asm/cache.h`, and `asm/barrier.h`. It is typically selected when the `sources/linux/arch/csky/mm` subtree is enabled.

## Risks
Architecture code is sensitive to ABI, register, cache, and memory-ordering assumptions; small logic changes can fail only on real hardware or SMP paths. Conditional compilation via `CONFIG_CPU_HAS_ICACHE_INS` can hide build or runtime regressions in less common configurations.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled. Runtime confidence comes from subsystem-specific kernel selftests, boot smoke tests, and architecture exercisers for the touched area. Important coverage should include configurations gated by `CONFIG_CPU_HAS_ICACHE_INS`.
