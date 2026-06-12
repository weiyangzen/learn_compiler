# Research: sources/gcc/libvtv/vtv_malloc.h

## Purpose
This header declares the custom VTV allocator and the small performance-measurement helpers shared with the runtime. It centralizes the alignment contract, exposed counters, and public allocator/protection APIs.

## Important APIs/Data Structures
- Important constants are `VTV_ALIGNMENT_MASK` and the `rdtsc()` helper used for optional cycle accounting.
- Public APIs are `__vtv_malloc_init`, `__vtv_malloc`, `__vtv_free`, `__vtv_malloc_protect`, `__vtv_malloc_unprotect`, `__vtv_malloc_stats`, `__vtv_malloc_dump_stats`, and `__vtv_count_mmapped_pages`.
- Public counters include `num_calls_to_mprotect`, `num_pages_protected`, `mprotect_cycles`, `regset_cycles`, and `regpair_cycles`.

## Control Flow
The header itself has no control flow beyond the architecture-specific inline `rdtsc()` variants and the Windows compatibility declarations for `mprotect`.

## Dependencies
It depends on `<stdlib.h>` and platform macros such as `__x86_64__`, `__i386__`, `__CYGWIN__`, and `__MINGW32__`.

## Integration Points
This header is included both by the allocator implementation and by runtime sources/tests that need to flip protections or inspect allocator stats.

## Risks
- Some declared counters conceptually belong to the runtime rather than the allocator, so users need the wider codebase context to understand ownership.

## Test/Build Signals
The file has no standalone driver. Its practical signal is successful compilation and linkage as a helper translation unit or header in the companion testcase.
