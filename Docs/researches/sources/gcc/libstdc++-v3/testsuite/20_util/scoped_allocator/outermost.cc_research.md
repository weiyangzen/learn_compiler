# Research: sources/gcc/libstdc++-v3/testsuite/20_util/scoped_allocator/outermost.cc

## Purpose
Checks the outermost allocator queries and nested allocator exposure rules of `std::scoped_allocator_adaptor`.
This is a compile-time semantic coverage; The file is compile-only and expresses the contract through type formation, `static_assert`, or overload-resolution checks.

## Important APIs/Data Structures
- Primary library surface: `std::scoped_allocator_adaptor`.
- Public headers under test: `<scoped_allocator>`.
- Local helper types: `alloc`, `X`, `nested_alloc`.
- Test entry points/helpers: `alloc()`, `nested_alloc()`, `outer_allocator()`, `construct()`, `test01()`.

## Control Flow
- The translation unit relies on compile-time checking inside `alloc()`, `nested_alloc()`, `outer_allocator()`, `construct()` or namespace-scope assertions.
- Compile-time validation is carried by `1` `static_assert` checks or equivalent dependent type formation.

## Dependencies
- Standard library dependencies: `<scoped_allocator>`.

## Integration Points
- The file cross-checks allocator propagation and allocator-aware construction behavior that containers depend on when nesting allocators.

## Risks
- The test is small, but it still depends on public-header behavior remaining stable across language modes and target-specific harness options.

## Test/Build Signals
- Harness mode: `compile { target c++11 `.
- Language mode signal: `c++11`.
- Passing is purely a compile-time signal: type formation and `static_assert` evaluation must succeed.
