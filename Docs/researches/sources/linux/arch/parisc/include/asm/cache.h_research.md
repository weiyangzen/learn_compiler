# Research: sources/linux/arch/parisc/include/asm/cache.h

## Purpose
Architecture header that defines PARISC cache geometry, cache helper declarations, and cache-related feature flags.

## Important APIs/Data Structures
Named structures: `struct seq_file`. Primary exported declarations: `parisc_cache_init`, `disable_sr_hashing_asm`, `disable_sr_hashing`, `free_sid`, `alloc_sid`, `show_cache_info`, `parisc_setup_cache_timing`. Important macros/constants: `L1_CACHE_BYTES`, `L1_CACHE_SHIFT`, `SMP_CACHE_BYTES`, `ARCH_DMA_MINALIGN`, `ARCH_KMALLOC_MINALIGN`, `arch_slab_minalign`, `cache_line_size`, `dma_get_cache_alignment`, `pdtlb`, `pitlb`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `__ASSEMBLER__`, `CONFIG_PA20`.

## Dependencies
Direct include dependencies: `asm/alternative.h`. Behavior/layout depends on config guards such as `__ASSEMBLER__`, `CONFIG_PA20`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Structure and typedef definitions are ABI- or layout-sensitive for any assembly, firmware, or userspace-facing code that consumes them. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior. Configuration splits under `__ASSEMBLER__`, `CONFIG_PA20` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
