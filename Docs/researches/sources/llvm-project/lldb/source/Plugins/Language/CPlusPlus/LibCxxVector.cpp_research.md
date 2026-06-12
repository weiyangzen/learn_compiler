# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/LibCxxVector.cpp

## Purpose
Implements libc++ std::vector and vector<bool> synthetic children.

## Important APIs/data structures
Defines LibcxxStdVectorSyntheticFrontEnd, LibcxxVectorBoolSyntheticFrontEnd, GetDataPointer, and LibcxxStdVectorSyntheticFrontEndCreator. Important fields are __begin_, __end_, __cap_/__end_cap_, packed bool storage, element type/size, count, base data address, and per-index child cache.

## Control flow
For normal vectors, Update resolves the data pointer via old/new compressed-pair layout, derives element type/size, and caches begin/end. Count is pointer distance divided by element size; children are created by address. For vector<bool>, Update reads __size_ and __begin_; GetChildAtIndex reads the containing byte, masks the bit, and creates a bool ValueObject from data.

## Dependencies
Depends on LibCxx.h, FormattersHelpers, ConstString, ValueObject, LLDB enumerations/forward declarations, and LLVM ErrorExtras.

## Integration points
Registered for libc++ vector; the creator selects the specialized vector<bool> frontend when template argument zero is bool.

## Risks
Pointer arithmetic must match element size and valid target addresses. vector<bool> assumes bit order within bytes and readable process memory. Old/new __cap_ compressed-pair handling is ABI-sensitive.

## Test/build signals
No local tests. Validate empty/default vectors, normal vectors, invalid start/end, non-byte-aligned distances, vector<bool> true/false bits, and child index lookup.
