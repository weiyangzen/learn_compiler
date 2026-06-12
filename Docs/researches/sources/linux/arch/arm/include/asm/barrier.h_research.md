# Research: sources/linux/arch/arm/include/asm/barrier.h

## Purpose
Defines the ARM32 barrier, idle-event, speculation, and heavy-memory-barrier primitives that underlie ordering throughout the architecture.

## Important APIs/data structures
- Event/idle primitives: `sev()`, `wfe()`, `wfi()`.
- Barrier primitives: `isb()`, `dsb()`, `dmb()`, `mb()`, `rmb()`, `wmb()`, `dma_rmb()`, `dma_wmb()`, `__smp_mb()`, `__smp_rmb()`, `__smp_wmb()`.
- Spectre-related helper `array_index_mask_nospec()` plus `CSDB`/`csdb()`.
- Optional heavy barrier indirection through `soc_mb` and `arm_heavy_mb`.

## Control flow
Macro definitions vary by architecture level and CPU configuration: ARMv7 uses architectural barrier instructions, older CPUs fall back to CP15 maintenance operations or compiler barriers. `mb()/wmb()` choose between full barriers and lightweight compiler barriers depending on SMP/DMA settings. `array_index_mask_nospec()` emits a compare-and-subtract-with-carry sequence followed by `CSDB` to prevent speculation past bounds checks.

## Dependencies
Depends on architecture version macros and generic `asm-generic/barrier.h`. Optional heavy barrier behavior depends on `CONFIG_ARM_HEAVY_MB` and an SoC-supplied callback.

## Integration points
Used everywhere in ARM low-level code and headers such as `mcpm_entry.c`, `arch_timer.h`, `cacheflush.h`, and `cmpxchg.h`. It is a foundational architecture contract for synchronization and speculation mitigation.

## Risks
Barrier definitions are extremely sensitive to architecture level and CPU errata assumptions. A wrong fallback on older CPUs would create silent ordering bugs. The no-op `wfe()` definition on very old architectures changes behavior expectations for wait loops.

## Test/build signals
Build signal is configuration-dependent macro expansion. Runtime validation is broad and indirect, affecting locking, SMP correctness, idle paths, DMA visibility, and speculation hardening.
