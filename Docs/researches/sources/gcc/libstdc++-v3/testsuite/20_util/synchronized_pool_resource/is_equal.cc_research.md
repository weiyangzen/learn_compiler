# Research: sources/gcc/libstdc++-v3/testsuite/20_util/synchronized_pool_resource/is_equal.cc

## Purpose
Verifies equality semantics for `std::pmr::synchronized_pool_resource` objects via the `memory_resource` comparison operators.

## Important APIs/data structures
- `std::pmr::synchronized_pool_resource`.
- `operator==` and `operator!=` inherited from `std::pmr::memory_resource`.
- `VERIFY` runtime assertions.

## Control flow
- `test01()` constructs two distinct synchronized pool resources.
- It checks self-equality for one object and confirms two separate resource instances compare unequal in both operand orders.
- `main()` runs the single test.

## Dependencies
- Public header: `<memory_resource>`.
- Testsuite header: `testsuite_hooks.h`.
- Thread-capable build settings via `-pthread` where applicable and `dg-require-gthreads`.

## Integration points
- Covers `do_is_equal` behavior indirectly through the public PMR comparison operators.
- Complements constructor and allocation tests by validating resource identity semantics.

## Risks
- The test only covers identity-based inequality, not interactions with derived resource types or aliasing through references.
- A conforming implementation that changes internal equality strategy but preserves observable results would not be distinguished here.

## Test/build signals
- `// { dg-do run { target c++17 } }`.
- Runtime `VERIFY` failures would indicate broken PMR equality dispatch for synchronized pool resources.
