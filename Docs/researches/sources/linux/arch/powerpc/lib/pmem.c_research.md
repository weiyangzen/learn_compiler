# Research: sources/linux/arch/powerpc/lib/pmem.c

## Purpose
This file implements PowerPC persistent-memory cache maintenance helpers, including flush-aware user copy and memcpy wrappers for NVDIMM-style persistence domains.

## Important APIs/Data Structures
Public APIs are `arch_wb_cache_pmem()`, `arch_invalidate_pmem()`, `copy_from_user_flushcache()`, and `memcpy_flushcache()`. The key internal helpers are `__clean_pmem_range()`, `__flush_pmem_range()`, and their feature-gated wrappers.

## Control Flow
The private range helpers compute the relevant cacheline-aligned start address and iterate across the covered cache blocks using `l1_dcache_shift()` / `l1_dcache_bytes()`. They emit PowerPC persistent cache maintenance instructions (`PPC_DCBSTPS` or `PPC_DCBFPS`) for each line. The public flush/writeback APIs simply convert pointer-plus-size into a range and call the proper helper. `copy_from_user_flushcache()` masks the user address, performs `__copy_from_user`, then cleans the destination range. `memcpy_flushcache()` does a normal memcpy followed by the same clean operation.

## Dependencies
It depends on `linux/libnvdimm.h`, generic string/uaccess helpers, cache geometry helpers from `asm/cacheflush.h`, and runtime CPU feature checks for `CPU_FTR_ARCH_207S`.

## Integration Points
This is the architecture side of `CONFIG_ARCH_HAS_PMEM_API` and `CONFIG_ARCH_HAS_UACCESS_FLUSHCACHE`. It integrates PowerPC cache-maintenance rules with persistent-memory and fs-dax style higher layers.

## Risks
On CPUs without `CPU_FTR_ARCH_207S`, the clean/flush wrappers become no-ops, so platform capability detection is critical. The code also assumes the relevant persistence semantics are achieved solely through these cache maintenance instructions.

## Test/Build Signals
The object is always built in this directory. `arch_wb_cache_pmem()` and `memcpy_flushcache()` are exported, which indicates expected consumption outside the local architecture library.
