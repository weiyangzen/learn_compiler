# Research: sources/gcc/libstdc++-v3/testsuite/20_util/synchronized_pool_resource/allocate_single.cc

## Purpose
Runs the `allocate.cc` synchronized pool allocation test body in a non-`-pthread` configuration.

## Important APIs/data structures
- Direct textual inclusion of `./allocate.cc`.
- DejaGnu directives omit the extra `-pthread` option while still requiring gthreads support.

## Control flow
- The file contains no independent test functions.
- Including `allocate.cc` reuses its `main()` and all four test cases unchanged.

## Dependencies
- Full dependency set is inherited from `allocate.cc`.
- The wrapper itself depends only on the preprocessor include relationship.

## Integration points
- Provides coverage for builds where thread library flags differ but `synchronized_pool_resource` is still available.
- Ensures the allocation behavior tested in `allocate.cc` is not accidentally coupled to `-pthread`.

## Risks
- Because it imports another translation unit wholesale, local changes to `allocate.cc` immediately redefine this file’s coverage.
- There is no wrapper-specific logic, so failures need to be interpreted through the included file.

## Test/build signals
- `// { dg-do run { target c++17 } }` with `dg-require-gthreads` marks a runtime C++17 test without extra pthread flags.
- Passing indicates the shared allocation test body succeeds in this alternate build configuration.
