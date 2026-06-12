# Research: sources/gcc/libstdc++-v3/testsuite/experimental/memory/shared_ptr/modifiers/reset_neg.cc

## Purpose
- This file validates the experimental `shared_ptr` specialization contract for the `reset_neg.cc` area, with `reset_neg` narrowing the check to one constructor, observer, modifier, or negative-compile regression.

## Important APIs/Data Structures
- Primary library surface: `experimental::shared_ptr`, `D::delete_count`, `shared_ptr`.
- Local test entrypoints are `test01`; they partition the scenario into small independent assertions.
- Local support types or aliases include `A, B, D, constA`, which model custom comparators, allocators, deleters, or data carriers when the API needs them.

## Control Flow
- The runtime flow is concentrated in `test01`, with `main` acting only as a thin harness entrypoint.

## Dependencies
- Direct header dependencies are `<experimental/memory>`.

## Integration Points
- The file integrates allocator, deleter, or pointer-category helpers with the experimental smart-pointer implementation to verify the same overload sets that user code instantiates.
- Compile-only placement means this file feeds the compiler front end and template machinery directly; no runtime harness setup is required for the signal it is trying to preserve.

## Risks
- The shared-pointer tests are vulnerable to subtle ownership, array specialization, and SFINAE regressions because many files exist specifically to lock down one overload edge.
- Compile-only tests can mask runtime bugs, so their value is mainly in preserving signatures, constraints, constexpr status, and diagnostic viability.

## Test/Build Signals
- DejaGnu directives: `// { dg-do compile { target c++14 } }`, `p1.reset(new B[1]); // { dg-error "no matching function" }`, `p1.reset(new B[5], D()); // { dg-error "no matching function" }`, `p1.reset(new constA[5]); // { dg-error "no matching function" }`, `p1.reset(new constA[5], D()); // { dg-error "no matching function" }`, `// { dg-prune-output "enable_if" }`.
- No `main` is needed because the file’s pass/fail signal is entirely compile-time.
