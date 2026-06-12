# Research: sources/linux/include/net/libeth/cache.h

## Purpose
This header provides compile-time cacheline layout assertions for libeth data structures. It helps drivers keep hot, read-mostly, read-write, and cold groups within expected cacheline-aligned sizes.

## Important APIs and Data Structures
The public macros are `libeth_cacheline_group_assert()`, `libeth_cacheline_struct_assert()`, and `libeth_cacheline_set_assert()`. Internal helpers compute one to three `SMP_CACHE_ALIGN()` group sizes and compare them against struct size or struct group marker offsets.

## Control Flow
Driver code places cacheline group begin/end markers in a structure, then invokes these macros in a compile-time context. On 64-bit systems with 64-byte cachelines, group and struct sizes must exactly match expected values. On other systems, the macros allow sizes less than or equal to the expected bounds while still asserting overall alignment.

## Dependencies
The header depends on `linux/cache.h`, `static_assert`, offset helpers, `SMP_CACHE_BYTES`, `SMP_CACHE_ALIGN()`, and macro utilities such as `CONCATENATE()` and `COUNT_ARGS()`.

## Integration Points
libeth-based drivers use these assertions near queue or descriptor structures to lock in cacheline-sensitive layout expectations. It complements `struct_group` cacheline annotations in hot path structures.

## Risks
These macros intentionally fail the build when layout changes. That is useful for performance-sensitive structs but can surprise architecture variants if expected sizes are too strict. The exact-size path only applies to 64-bit, 64-byte-cacheline builds, so other architectures get weaker but portable bounds checking.

## Test and Build Signals
Signals are compile-time: successful builds across 64-byte and non-64-byte cacheline architectures, assertion failures after unintended struct layout changes, and alignment checks for structures using libeth cacheline grouping.
