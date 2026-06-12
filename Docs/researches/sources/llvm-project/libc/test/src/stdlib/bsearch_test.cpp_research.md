# Research: sources/llvm-project/libc/test/src/stdlib/bsearch_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/stdlib/bsearch_test.cpp` tests LLVM libc's binary search implementation over sorted integer arrays.

## Important APIs/Data Structures
The important API is `LIBC_NAMESPACE::bsearch(const void *, const void *, size_t, size_t, int (*)(const void *, const void *))`. The local `int_compare` comparator type-erases `int` comparisons for the C callback interface.

## Control Flow
Tests first verify null/zero-size/zero-element-size inputs return null. The main array test searches every present key across every prefix length and checks several absent keys. `SameKeyAndArray` verifies the permitted case where the key pointer is also the base pointer.

## Dependencies
Dependencies are `src/stdlib/bsearch.h`, `test/UnitTest/Test.h`, and `hdr/types/size_t.h`. CMake links `libc.src.stdlib.bsearch` and the size type proxy.

## Integration Points
It integrates the public `bsearch` entry point with the `libc-stdlib-tests` suite and validates callback-based ordering.

## Risks
Risks include no duplicate-key expectations, no custom element structures, and no intentionally inconsistent comparator. The tests assume sorted input and focus on return/null behavior, not complexity.

## Test/Build Signals
Build signal: the target links the libc `bsearch` implementation. Test signal: present keys return matching elements, absent keys and invalid inputs return null, and key/base aliasing works.
