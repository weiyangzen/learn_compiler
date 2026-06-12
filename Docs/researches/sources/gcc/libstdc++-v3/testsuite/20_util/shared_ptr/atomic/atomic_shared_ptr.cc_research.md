# Research: sources/gcc/libstdc++-v3/testsuite/20_util/shared_ptr/atomic/atomic_shared_ptr.cc

## Purpose
Provides broad runtime coverage for `std::atomic<std::shared_ptr<T>>`, including lock-free reporting, compare/exchange, wait/notify, refcount accounting, and defect reports.
This is a feature availability and semantic coverage; The file first checks the feature-test macro contract and then exercises representative trait or runtime behavior for the feature.

## Important APIs/Data Structures
- Primary library surface: `std::shared_ptr`.
- Public headers under test: `<memory>`, `<thread>`, `<testsuite_hooks.h>`.
- Test entry points/helpers: `test_is_lock_free()`, `test_atomic_shared_ptr()`, `test_wait_notify()`, `test_counting()`, `test_lwg3893()`.
- Feature gates checked directly: `__cpp_lib_atomic_shared_ptr`.

## Control Flow
- `main()` dispatches to `test_is_lock_free()`, `test_atomic_shared_ptr()`, `test_wait_notify()`, `test_counting()`, `test_lwg3893()`.
- Runtime validation is carried by `38` `VERIFY` checks that assert observable behavior.
- Compile-time validation is carried by `1` `static_assert` checks or equivalent dependent type formation.

## Dependencies
- Standard library dependencies: `<memory>`, `<thread>`.
- GCC testsuite scaffolding: `<testsuite_hooks.h>`.
- Harness directives influence the build with `gthreads`, `"-pthread" { target pthread`, `libatomic`, `no_pch`.

## Integration Points
- Integrates with the library’s feature-test macro surface, so header versioning and implementation availability must stay aligned.
- Integrates with the libstdc++ testsuite runtime harness through `VERIFY`, making behavioral regressions visible as executable failures.
- This case sits in the smart-pointer test matrix, so it complements constructor, assignment, cast, comparison, and atomic coverage for the same facility.

## Risks
- The wait/notify path depends on thread support and libatomic-enabled builds, so platform configuration issues can mask semantic regressions.
- Many cases encode historical DRs and regression numbers, so small implementation refactors can silently reopen previously fixed ownership or overload-resolution bugs.

## Test/Build Signals
- Harness mode: `run { target c++20 `.
- Language mode signal: `c++20`.
- Passing requires the test binary to execute without triggering `VERIFY` failures.
- Preprocessor checks fail early if the header advertises the wrong feature-test macro value.
