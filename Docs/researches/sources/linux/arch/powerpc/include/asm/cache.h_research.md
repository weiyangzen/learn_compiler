# Research: sources/linux/arch/powerpc/include/asm/cache.h

## Purpose
Defines cache-line geometry, cache metadata structures, and low-level cache-management instructions for PowerPC. It abstracts enough of the cache hierarchy for MM, DMA, and low-level maintenance code.

## Important APIs/Data Structures
Important definitions include `L1_CACHE_SHIFT`, `L1_CACHE_BYTES`, `SMP_CACHE_BYTES`, `IFETCH_ALIGN_*`, `ARCH_DMA_MINALIGN` when relevant, `struct ppc_cache_info`, `struct ppc64_caches`, cache-size accessors like `l1_dcache_bytes()`, optional L2/L3 control register hooks, and instruction/data cache ops `dcbz`, `dcbi`, `dcbf`, `dcbst`, `icbi`, `iccci`.

## Control Flow
Compile-time config chooses default cache-line geometry for various CPU families, while PPC64 can instead read runtime-populated `ppc64_caches` values through inline accessors. The inline maintenance helpers then emit the corresponding cache instructions directly on supplied addresses.

## Dependencies
Depends on architecture config, runtime cache-discovery code populating `ppc64_caches`, and optional Book3S 32-bit L2/L3 control register support.

## Integration Points
Used by cacheflush, DMA, MM, memcpy/mapping, and low-level performance-sensitive code that needs line sizes or explicit cache maintenance.

## Risks
Wrong cache geometry can break alignment assumptions and cache flush coverage. Direct inline cache instructions are also hazardous if called on the wrong addresses or CPU types.

## Test/Build Signals
Build signal is successful compilation across PPC32/PPC64 families. Runtime signals are coherent DMA behavior, correct icache/dcache maintenance, and sensible reported cache sizes on PPC64.
