# Research: sources/gcc/libstdc++-v3/testsuite/experimental/memory/shared_ptr/cons/copy_ctor_neg.cc

## Purpose
- This file validates the experimental `shared_ptr` specialization contract for the `copy_ctor_neg.cc` area, with `copy_ctor_neg` narrowing the check to one constructor, observer, modifier, or negative-compile regression.

## Important APIs/Data Structures
- Primary library surface: `experimental::shared_ptr`, `shared_ptr`.
- Local test entrypoints are `test01, test02, main`; they partition the scenario into small independent assertions.
- Local support types or aliases include `A, B`, which model custom comparators, allocators, deleters, or data carriers when the API needs them.

## Control Flow
- Control starts in `test01` and proceeds through `test02` before `main` dispatches them in source order.

## Dependencies
- Direct header dependencies are `<experimental/memory>`.

## Integration Points
- The file integrates allocator, deleter, or pointer-category helpers with the experimental smart-pointer implementation to verify the same overload sets that user code instantiates.
- Compile-only placement means this file feeds the compiler front end and template machinery directly; no runtime harness setup is required for the signal it is trying to preserve.

## Risks
- The shared-pointer tests are vulnerable to subtle ownership, array specialization, and SFINAE regressions because many files exist specifically to lock down one overload edge.
- Compile-only tests can mask runtime bugs, so their value is mainly in preserving signatures, constraints, constexpr status, and diagnostic viability.

## Test/Build Signals
- DejaGnu directives: `// { dg-do compile { target c++14 } }`, `a = std::experimental::shared_ptr<B[3]> (new B[3]); // { dg-error "no match " }`, `std::experimental::shared_ptr<A[2]> spa(a); // { dg-error "no matching" }`, `// { dg-prune-output "enable_if" }`.
- A `main` function is present, so the harness builds and executes the file as a normal testsuite binary when target gates allow it.
