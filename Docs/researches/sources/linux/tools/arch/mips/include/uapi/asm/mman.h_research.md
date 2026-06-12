# Research: sources/linux/tools/arch/mips/include/uapi/asm/mman.h

## Purpose
This tools UAPI header supplies MIPS memory mapping and madvise constants directly, plus compatibility definitions missing from native headers for perf.

## Important APIs/Data Structures
- Defines `MADV_*` values such as `MADV_DONTNEED`, `MADV_FREE`, `MADV_DONTFORK`, `MADV_MERGEABLE`, `MADV_HUGEPAGE`, `MADV_HWPOISON`, and `MADV_SOFT_OFFLINE`.
- Defines MIPS `MAP_*` values such as `MAP_FIXED`, `MAP_NORESERVE`, `MAP_ANONYMOUS`, `MAP_GROWSDOWN`, `MAP_DENYWRITE`, `MAP_LOCKED`, `MAP_POPULATE`, `MAP_NONBLOCK`, `MAP_STACK`, and `MAP_HUGETLB`.
- Defines `PROT_*` values including grow-up/down and semaphore flags.
- Defines `MAP_32BIT` and `MAP_UNINITIALIZED` as `0` compatibility shims.

## Control Flow
There is no runtime flow. Constants are selected at preprocessing time.

## Dependencies
The file is self-contained and does not include generic mman headers.

## Integration Points
Perf mmap flag decoding and architecture-neutral tools code use this header to compile and interpret MIPS-specific flags.

## Risks
The direct constant table must stay synchronized with MIPS UAPI. `MAP_32BIT` and `MAP_UNINITIALIZED` are zero-valued compatibility shims and should not be treated as supported flags.

## Test/Build Signals
Successful MIPS tools builds and mmap/madvise flag decoding tests against known MIPS numeric values are the expected signals.
