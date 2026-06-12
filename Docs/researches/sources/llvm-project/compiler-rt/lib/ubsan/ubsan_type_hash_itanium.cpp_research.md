# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_type_hash_itanium.cpp

## Purpose

`ubsan_type_hash_itanium.cpp` implements UBSan dynamic type checks for the Itanium C++ ABI.

## Important APIs and Data Structures

It defines ABI mirror classes for `__class_type_info`, `__si_class_type_info`, `__vmi_class_type_info`, helpers such as `getTypeCacheHashTableBucket()`, `isDerivedFromAtOffset()`, `findBaseAtOffset()`, `VtablePrefix`, `getDynamicTypeInfoFromObject()`, `getDynamicTypeInfoFromVtable()`, `checkDynamicType()`, and Itanium `checkTypeInfoEquality()`.

## Control Flow

The implementation reads the vtable prefix, validates offset-to-top, finds the most-derived type, walks base-class metadata to determine whether the expected type appears at offset zero, updates the hash cache, and returns dynamic type information for diagnostics.

## Dependencies

It depends on Itanium RTTI layout, `std::type_info`, sanitizer memory helpers, `ubsan_type_hash.h`, and platform support for the Itanium C++ ABI.

## Integration Points

C++ UBSan vptr handlers call this implementation on Itanium-family targets to validate dynamic type metadata and format actual type notes.

## Risks

RTTI layout assumptions are ABI-specific. Corrupt vtables can point to invalid memory, so prefix sanity checks are critical. Multiple/virtual inheritance traversal must preserve offset semantics.

## Test and Build Signals

Runtime signals include vptr sanitizer tests for single, multiple, and virtual inheritance; valid casts caching successfully; corrupted vptrs producing bounded diagnostics; and type-info equality working across ABI quirks.
