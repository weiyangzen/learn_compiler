# Research: sources/llvm-project/libcxx/test/support/atomic_helpers.h

## Purpose
Provides reusable libc++ atomic test fixtures: compiler-specific lock-free status detection, representative user-defined atomic payload types, and type-suite runners that instantiate tests over integral, pointer, floating, and custom atomic-compatible types.

## Important APIs/data structures
`LockFreeStatus` models compiler macro values as `unknown`, `never`, `sometimes`, and `always`. `LockFreeStatusInfo<T>` maps a type to the appropriate compiler atomic lock-free macro when its size and alignment resemble a fundamental type. `UserAtomicType` and `LargeUserAtomicType` exercise user-defined atomics, including an intentionally non-lock-free large object. `TestEachIntegralType`, `TestEachFloatingPointType`, `TestEachPointerType`, and `TestEachAtomicType` call a template test functor across curated type sets.

## Control flow
Preprocessor branches select Clang, GCC, or MSVC lock-free macro definitions. Compile-time assertions validate known fundamental lock-free expectations. The type-suite functors run by constructing `TestFunctor<T>()()` for each supported type.

## Dependencies
Uses `<cassert>`, `<cstdint>`, `<cstddef>`, `<type_traits>`, and `test_macros.h` for compiler feature macros, `TEST_NOEXCEPT`, and alignment helpers.

## Integration points
Included by atomic tests that need consistent coverage across scalar, pointer, and custom object types without duplicating type lists. MSVC support supplies a local approximation for lock-free macro values.

## Risks
`LockFreeStatusInfo` depends on a size/alignment heuristic and can report `unknown` for types that might be lock-free on a specific ABI. `LargeUserAtomicType` may require libatomic support on some targets.

## Test/build signals
Successful compilation validates compiler branch coverage and static assertions. Runtime tests using `TestEachAtomicType` signal support gaps through failed instantiations, assertions, or missing libatomic linkage.
