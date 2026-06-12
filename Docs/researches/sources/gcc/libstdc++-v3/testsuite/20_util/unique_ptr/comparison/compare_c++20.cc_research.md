# Research: sources/gcc/libstdc++-v3/testsuite/20_util/unique_ptr/comparison/compare_c++20.cc

## Purpose
This runtime test exercises a `std::unique_ptr` comparison rule and validates the observable behavior with `VERIFY` checks or equivalent assertions.

## Important APIs/Data Structures
Primary headers: `<memory>`, `<testsuite_hooks.h>`. The file is mostly declarative and relies on standard-library templates directly, without much local scaffolding. Key validation primitives: `VERIFY` from `<testsuite_hooks.h>`. Notable standard types used here: `std::is_eq`, `std::is_gt`, `std::is_lt`, `std::is_neq`, `std::unique_ptr`.

## Control Flow
The file has no runtime control path; translation succeeds or fails based on template instantiation alone. The runtime path performs 48 `VERIFY` checks.

## Dependencies
The source depends on `<memory>`, `<testsuite_hooks.h>`. It is gated for c++20. `<testsuite_hooks.h>` supplies the libstdc++ `VERIFY` harness.

## Integration Points
It integrates `unique_ptr` semantics with deleter traits, pointer aliases, array specializations, and comparison/hash/customization points exposed by `<memory>`.

## Risks
Runtime tests can miss template-edge cases that compile-only negative coverage would catch, especially for cv/ref qualification and overload ranking.

## Test/Build Signals
The testsuite directive is `run` in c++20 mode. A pass requires the program to build and execute successfully under the harness. Runtime success is reported through `VERIFY` assertions from the testsuite hooks.
