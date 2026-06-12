# Research: sources/linux/tools/include/uapi/asm-generic/mman-common.h

## Purpose

`mman-common.h` defines generic Linux memory protection, mapping, locking, sync, and madvise constants.

## Important APIs and Data Structures

Important macros include `PROT_*`, `MAP_TYPE`, `MAP_FIXED`, `MAP_ANONYMOUS`, `MAP_POPULATE`, `MAP_STACK`, `MAP_HUGETLB`, `MAP_SYNC`, `MAP_FIXED_NOREPLACE`, `MLOCK_ONFAULT`, `MS_*`, `MADV_*`, `MAP_FILE`, and protection-key constants.

## Control Flow

There is no runtime flow. The file is a UAPI constant table.

## Dependencies

The file is self-contained.

## Integration Points

It is included by generic mman headers and indirectly by nolibc mapping wrappers and tools that need Linux mmap/madvise constants.

## Risks

These constants are ABI-visible. Adding or changing values must match kernel behavior and architecture-specific overrides.

## Test and Build Signals

Signals include compile tests for mapping constants, mmap/mprotect/madvise runtime tests, and cross-architecture checks against expected UAPI values.
