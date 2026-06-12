# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_type_hash.cpp

## Purpose

`ubsan_type_hash.cpp` provides shared storage and fallback type-info equality for UBSan vptr type checks.

## Important APIs and Data Structures

It defines exported `__ubsan_vptr_type_cache[VptrTypeCacheSize]` and a weak default `checkTypeInfoEquality()` behavior for builds that do not use ABI-specific implementations.

## Control Flow

Dynamic type checks consult or update the cache based on hash modulo cache size. Type-info equality falls back to pointer equality unless an ABI-specific file overrides or supplies richer comparison.

## Dependencies

It depends on `ubsan_type_hash.h` and sanitizer interface attributes.

## Integration Points

C++ UBSan handlers and compiler-generated inline cache checks share the exported cache. ABI-specific Itanium/Windows files implement the actual dynamic type walk.

## Risks

The cache is a lossy hash table, so hash collision behavior and memory visibility matter. Type-info equality must match target ABI semantics to avoid false reports or missed errors.

## Test and Build Signals

Build signals are vptr sanitizer runtime linkage. Runtime signals include cache hits after successful dynamic type checks and correct type equality behavior on the selected ABI.
