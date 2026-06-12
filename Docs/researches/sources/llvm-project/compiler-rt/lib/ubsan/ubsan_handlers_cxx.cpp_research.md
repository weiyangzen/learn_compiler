# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_handlers_cxx.cpp

## Purpose

`ubsan_handlers_cxx.cpp` implements C++-specific UBSan handling for dynamic type cache misses and CFI bad-type delegation.

## Important APIs and Data Structures

Key APIs are `HandleDynamicTypeCacheMiss()`, `__ubsan_handle_dynamic_type_cache_miss()`, `__ubsan_handle_dynamic_type_cache_miss_abort()`, and the C wrapper `__ubsan_handle_cfi_bad_type()`.

## Control Flow

On a dynamic type cache miss, the handler computes the hash, asks `checkDynamicType()` whether the object has the expected type, updates the cache on success, and reports invalid vptr use on failure. It can also emit notes about the object's actual dynamic type. Abort variants call `Die()` after failed reporting.

## Dependencies

It depends on handler metadata, diagnostics, `ubsan_type_hash`, value/location structures, sanitizer common helpers, and ABI-specific dynamic type support from Itanium or Windows implementations.

## Integration Points

Clang's vptr sanitizer and CFI instrumentation call these functions. The file bridges common handler diagnostics with ABI-specific type-info parsing and the shared `__ubsan_vptr_type_cache`.

## Risks

Dynamic type checks depend on vtable layout validity and cache hash behavior. Invalid vptrs may point to corrupt memory, so sanity checks and non-crashing diagnostics are important. Cache updates must not incorrectly bless mismatched objects.

## Test and Build Signals

Runtime signals include vptr sanitizer tests for valid/invalid dynamic casts, cache-hit behavior after first miss, abort behavior, and CFI bad-type reports that include useful dynamic type notes when available.
