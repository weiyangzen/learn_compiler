# Research: sources/linux/tools/include/uapi/linux/mman.h

## Purpose

`mman.h` defines generic memory-management UAPI constants for remap behavior, overcommit policy, shared/private mmap flags, huge-page size encodings, and cache-stat query structures.

## Important APIs and Data Structures

Important macros include `MREMAP_MAYMOVE`, `MREMAP_FIXED`, `MREMAP_DONTUNMAP`, `OVERCOMMIT_*`, `MAP_SHARED`, `MAP_PRIVATE`, `MAP_SHARED_VALIDATE`, `MAP_DROPPABLE`, `MAP_HUGE_SHIFT`, `MAP_HUGE_MASK`, and `MAP_HUGE_*` size encodings. `struct cachestat_range` identifies a file range, and `struct cachestat` reports cached, dirty, writeback, evicted, and recently evicted pages.

## Control Flow

Userspace passes these flags to memory syscalls such as `mmap`, `mremap`, and cache-stat related interfaces. Huge-page requests encode the desired size in the mmap flags.

## Dependencies

The header includes `<asm/mman.h>`, `<asm-generic/hugetlb_encode.h>`, and `<linux/types.h>`. Architecture-specific mmap flags come from the asm header.

## Integration Points

It integrates generic Linux memory APIs with architecture-specific mmap constants and hugetlb size encodings shared with `memfd.h`.

## Risks

Flag availability and semantics can be architecture- or kernel-version-dependent. `MAP_SHARED_VALIDATE` is not a simple alias for `MAP_SHARED`; it asks the kernel to reject unknown extension flags. Huge page requests can fail due to system configuration.

## Test and Build Signals

Signals include mmap/mremap compile tests, flag value compatibility checks, hugepage mapping tests for configured sizes, and cache-stat structure size/field validation.
