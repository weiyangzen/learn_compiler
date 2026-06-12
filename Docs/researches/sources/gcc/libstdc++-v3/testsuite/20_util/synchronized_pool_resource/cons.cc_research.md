# Research: sources/gcc/libstdc++-v3/testsuite/20_util/synchronized_pool_resource/cons.cc

## Purpose
Checks constructor behavior, upstream resource selection, and special member traits for `std::pmr::synchronized_pool_resource`, including construction of a derived class.

## Important APIs/data structures
- `std::pmr::synchronized_pool_resource`.
- `std::pmr::pool_options`.
- Testsuite helpers `__gnu_test::memory_resource` and `__gnu_test::default_resource_mgr`.
- Type traits: `std::is_copy_constructible_v`, `std::is_copy_assignable_v`, `std::is_destructible_v`.

## Control flow
- `test01()` installs a temporary default resource, constructs pool resources using every constructor form, and checks `upstream_resource()` returns the expected resource pointer.
- It also asserts the class is non-copyable but destructible.
- `test02()` repeats the same matrix using a derived type that inherits constructors, confirming constructor forwarding and traits remain valid for subclasses.
- `main()` executes both tests.

## Dependencies
- Public header: `<memory_resource>`.
- Testsuite headers: `testsuite_hooks.h`, `testsuite_allocator.h`.
- Threading-enabled configuration via `-pthread` where available and `dg-require-gthreads`.

## Integration points
- Serves as the constructor-focused counterpart to the allocation/release tests in the same directory.
- The default-resource manager ties the test to global PMR state handling in libstdc++.
- Reused by `cons_single.cc` for a non-`-pthread` build.

## Risks
- The test assumes no hidden copies or moves are introduced; trait assertions are broad but do not inspect protected base implementation details.
- Constructor expectations are pointer-identity checks, so regressions in default-resource plumbing are caught, but nuanced option normalization is not.

## Test/build signals
- `// { dg-do run { target c++17 } }`, optional `-pthread`, and `dg-require-gthreads`.
- Runtime `VERIFY` checks cover upstream selection.
- Compile-time `static_assert` checks cover special member properties.
