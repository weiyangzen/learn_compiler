# Research: sources/linux/tools/arch/alpha/include/uapi/asm/mman.h

## Purpose
This UAPI mirror defines Alpha-specific memory mapping and memory advice constants for tools builds.

## Important APIs/Data Structures
It defines `MADV_*`, `MAP_*`, and `PROT_*` values, including Alpha-specific numeric assignments for `MAP_ANONYMOUS`, `MAP_FIXED`, `MAP_GROWSDOWN`, protection grow flags, `MADV_HWPOISON`, `MADV_SOFT_OFFLINE`, and compatibility constants `MAP_32BIT` and `MAP_UNINITIALIZED` as zero.

## Control Flow
There is no runtime flow; constants are consumed at compile time by tools that parse or issue mmap/madvise-related values.

## Dependencies
It is self-contained for the listed constants and intentionally mirrors kernel UAPI rather than including the generic mman header.

## Integration Points
Perf and other tools can use this header when building or decoding Alpha-specific syscall ABI data.

## Risks
These values are ABI-sensitive. Incorrect values would make tools misdecode traces or pass wrong flags to syscalls when targeting Alpha.

## Test/Build Signals
Compile-time inclusion by Alpha-targeted tools and comparisons against kernel UAPI headers are the main validation signals.
