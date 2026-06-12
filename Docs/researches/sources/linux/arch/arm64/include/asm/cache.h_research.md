# Research: sources/linux/arch/arm64/include/asm/cache.h

## Purpose
Defines core cache geometry constants and helpers for cache-line sizing, DMA alignment, aliasing detection, and effective CTR/CLIDR register interpretation.

## Important APIs/Data Structures
- Functions and entry points: `arch_slab_minalign`, `icache_is_aliasing`, `cache_type_cwg`, `cache_line_size_of_cpu`, `arch_sync_dma_flush`, `arch_compact_of_hwid`, `read_cpuid_effective_cachetype`, `kasan_hw_tags_enabled`, ....
- Important macros/constants: `__ASM_CACHE_H`, `L1_CACHE_SHIFT`, `L1_CACHE_BYTES`, `CLIDR_LOUU_SHIFT`, `CLIDR_LOC_SHIFT`, `CLIDR_LOUIS_SHIFT`, `CLIDR_LOUU`, `CLIDR_LOC`, `CLIDR_LOUIS`, `CLIDR_CTYPE_SHIFT`, ....

## Control Flow
Most logic is inline register decoding. Helpers such as `arch_slab_minalign()`, `cache_line_size_of_cpu()`, and `arch_compact_of_hwid()` choose alignment and compressed hardware IDs from runtime CPU state while falling back conservatively when encodings are unusable.

## Dependencies
- Direct header dependencies: `<linux/bitops.h>`, `<linux/kasan-enabled.h>`, `<asm/cputype.h>`, `<asm/mte-def.h>`, `<asm/sysreg.h>`.
- Configuration gates visible in this file: `CONFIG_KASAN_HW_TAGS`, `CONFIG_KASAN_SW_TAGS`.
- Supports assembly-specific inclusion paths, so callers must include it from the correct language context.

## Integration Points
Used by slab allocation, DMA alignment rules, cache maintenance, and CPU topology code that needs consistent cache identity information.

## Risks
Alignment or aliasing mistakes here can cause data corruption, stale instruction fetches, or invalid cache sharing assumptions that only appear under DMA or heterogeneous CPU topologies.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_KASAN_HW_TAGS`, `CONFIG_KASAN_SW_TAGS`, so meaningful coverage depends on building the relevant arm64 configurations. It has split C/assembly inclusion paths, so one common failure mode is using it from the wrong compilation context.
