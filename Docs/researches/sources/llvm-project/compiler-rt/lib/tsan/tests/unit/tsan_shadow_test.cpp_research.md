# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/unit/tsan_shadow_test.cpp

## Purpose
This file tests TSan shadow-cell encoding and platform shadow-memory mappings.

## Important APIs/data structures
It uses `Shadow`, `FastState`, mapping helpers from `tsan_platform.h`, `CheckShadow`, `Region`, `MappingTest`, and `ForEachMapping`.

## Control flow
The `Shadow` test validates access mask, sid, epoch, size, read/write, atomic, freed marker, and read/atomic comparison behavior. Mapping tests verify memory-to-shadow/meta relationships, ceiling calculations, and region overlap constraints for every mapping.

## Dependencies
It depends on `tsan_platform.h`, `tsan_rtl.h`, and gtest.

## Integration points
These tests cover the packed representation from `tsan_shadow.h` and address mapping contracts used by instrumentation and metadata lookup.

## Risks
Platform mappings are architecture-specific and easy to break with virtual-address layout changes. Bitfield encoding is endian-sensitive.

## Test/build signals
Passing shadow tests and compile-time mapping checks indicate shadow memory layout is internally consistent.
