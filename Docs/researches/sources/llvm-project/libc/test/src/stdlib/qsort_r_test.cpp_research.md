# Research: sources/llvm-project/libc/test/src/stdlib/qsort_r_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/stdlib/qsort_r_test.cpp` tests LLVM libc's reentrant sort API, including comparator context forwarding.

## Important APIs/Data Structures
The important API is `LIBC_NAMESPACE::qsort_r(void *, size_t, size_t, int (*)(const void *, const void *, void *), void *)`. Local helpers include `int_compare_count`, `PriorityVal`, `compare_priority_val`, and `type_erased_comp<T>`.

## Control Flow
The sorted and reverse-sorted array tests sort integers and count comparator calls through the context pointer. `SafeTypeErasure` sorts a struct array using a type-erased comparator that recovers a typed comparator function from the context argument.

## Dependencies
Dependencies are `src/stdlib/qsort_r.h`, `Test.h`, and `hdr/types/size_t.h`. CMake links `libc.src.stdlib.qsort_r`.

## Integration Points
It integrates context-aware sorting into `libc-stdlib-tests` and documents a safe pattern for using typed C++ comparators through the C `qsort_r` ABI.

## Risks
Risks include limited array shapes compared with `SortingTest.h`, no duplicate stability expectations, and no comparator failure behavior. The priority comparator subtracts priorities, which is acceptable for the test data but not a general pattern.

## Test/Build Signals
Build signal: the callback and context signatures compile against libc `qsort_r`. Test signal: arrays are ordered and comparator context is invoked enough times to prove it was used.
