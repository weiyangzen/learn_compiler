# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.types.operations/atomics.types.operations.req/copy.assign.ptr.volatile.verify.cpp

## Purpose
This negative test verifies that volatile copy assignment for `std::atomic<int*>` is deleted.

## Important APIs/Data Structures
It uses `std::atomic<int*>`. The relevant member operation is `atomic& operator=(const atomic&) volatile = delete`.

## Control Flow
Function `f()` declares a volatile atomic pointer and a non-volatile atomic pointer, then attempts `obj1 = obj2`. The annotated line must fail overload resolution by selecting a deleted assignment operator.

## Dependencies
The file includes only `<atomic>` and relies on the verify-test runner for `expected-error` handling.

## Integration Points
It tests the pointer specialization's copy-assignment constraints in the required atomic operations suite.

## Risks
If the assignment compiles, atomic pointer objects could accidentally become copy-assignable in a forbidden volatile context. Diagnostic wording changes can also require annotation updates.

## Test/Build Signals
This `.verify.cpp` test passes when compilation fails with the expected deleted-operator diagnostic.
