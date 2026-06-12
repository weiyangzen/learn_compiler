# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_find.last.of/pointer_size_size.pass.cpp

## Purpose
This test verifies `std::basic_string::find_last_of(const charT* s, size_type pos, size_type n) const`, including C++20 `constexpr` behavior. It searches backward for membership in exactly the first `n` pointer characters.

## Important APIs/Data Structures
The focal API is `basic_string::find_last_of(pointer, pos, n)`. The important data values are explicit `pos`, explicit set length `n`, exact expected indexes, and `S::npos`.

## Control Flow
The helper asserts `noexcept`, checks exact results, and validates successful indexes are `<= pos` and inside the haystack. `test0` through `test3` enumerate empty, 5-character, 10-character, and 20-character haystacks against many bounded set lengths. The aggregate test instantiates both allocator variants and C++20 static evaluation.

## Dependencies
The file includes `<string>` and `<cassert>`, plus `test_macros.h` and `min_allocator.h`. It uses libc++ test macros for constexpr annotation, standard-version gating, and `noexcept`.

## Integration Points
This file is the length-aware pointer overload in the `find_last_of` operation family. It is the conformance check most directly tied to non-null-terminated search buffers.

## Risks
Ignoring `n`, mishandling `n == 0`, or scanning past the bounded set are the main pointer-length risks. Reverse search also risks off-by-one errors around `pos = size()`, `pos > size()`, and index 0.

## Test/Build Signals
The pass signal is exact assertion success at runtime and successful C++20 `static_assert(test())`. Failures identify the faulty reverse membership case by its position and set-length combination.
