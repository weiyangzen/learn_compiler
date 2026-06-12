# Research: sources/gcc/libstdc++-v3/testsuite/20_util/shared_ptr/comparison/less.cc

## Purpose
Validates the comparison surface of `std::shared_ptr`, with `less` covering one ordering or equality corner case.
This is a feature availability and semantic coverage; The file first checks the feature-test macro contract and then exercises representative trait or runtime behavior for the feature.

## Important APIs/Data Structures
- Primary library surface: `std::shared_ptr`.
- Public headers under test: `<memory>`, `<testsuite_hooks.h>`.
- Local helper types: `A`.
- Test entry points/helpers: `operator()`, `test01()`, `test02()`, `test03()`.
- Feature gates checked directly: `__cpp_lib_three_way_comparison`.

## Control Flow
- `main()` dispatches to `test01()`, `test02()`, `test03()`.
- Runtime validation is carried by `7` `VERIFY` checks that assert observable behavior.

## Dependencies
- Standard library dependencies: `<memory>`.
- GCC testsuite scaffolding: `<testsuite_hooks.h>`.
- Harness directives influence the build with `hosted`.

## Integration Points
- Integrates with the library’s feature-test macro surface, so header versioning and implementation availability must stay aligned.
- Integrates with the libstdc++ testsuite runtime harness through `VERIFY`, making behavioral regressions visible as executable failures.
- This case sits in the smart-pointer test matrix, so it complements constructor, assignment, cast, comparison, and atomic coverage for the same facility.

## Risks
- Many cases encode historical DRs and regression numbers, so small implementation refactors can silently reopen previously fixed ownership or overload-resolution bugs.

## Test/Build Signals
- Harness mode: `run { target c++11 `.
- Language mode signal: `c++11`.
- Passing requires the test binary to execute without triggering `VERIFY` failures.
- Preprocessor checks fail early if the header advertises the wrong feature-test macro value.
