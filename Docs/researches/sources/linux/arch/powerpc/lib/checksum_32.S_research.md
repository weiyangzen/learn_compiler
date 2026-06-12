# Research: sources/linux/arch/powerpc/lib/checksum_32.S

## Purpose
This file provides 32-bit PowerPC assembly implementations of IP-style one's-complement checksum routines and the combined checksum-plus-copy helper used by networking and user-copy style paths.

## Important APIs/Data Structures
Exported entry points are `__csum_partial`, `csum_partial_copy_generic`, and `csum_ipv6_magic`. The key structural elements are the unrolled copy/checksum macros `CSUM_COPY_16_BYTES_WITHEX` and `CSUM_COPY_16_BYTES_EXCODE`, plus exception-table entries built with `EX_TABLE`.

## Control Flow
`__csum_partial` aligns the source, accumulates 16-byte groups with carry propagation via `adde`, then handles 2-byte and 1-byte tails before folding the final carry. `csum_partial_copy_generic` first aligns the destination, then runs a cacheline-oriented loop using `dcbt` and `dcbz`, updating checksum state while storing to the destination. Fault labels distinguish read faults from write faults, and the handler returns `0` on any access exception. `csum_ipv6_magic` sums both IPv6 addresses plus protocol/length metadata and returns the complemented folded 16-bit result.

## Dependencies
It depends on `asm/ppc_asm.h`, cache geometry macros from `asm/cache.h`, exception-table machinery, and network checksum conventions from the generic kernel.

## Integration Points
The symbols are exported for wider kernel use. The makefile includes this object through `checksum_$(BITS).o`, so it is the active checksum backend on 32-bit PowerPC builds.

## Risks
The code is highly alignment-sensitive and depends on precise carry handling. The combined copy path uses cache-block zeroing, so incorrect assumptions about cacheability or exception handling would corrupt the destination or checksum result.

## Test/Build Signals
The file is always selected on 32-bit builds through `obj-y += checksum_$(BITS).o`. It has no local selftest, so the main signals are symbol export, assembly exception-table coverage, and continued linkage from the architecture library.
