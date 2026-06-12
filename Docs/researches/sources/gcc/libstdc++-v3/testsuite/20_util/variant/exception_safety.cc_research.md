# Research: sources/gcc/libstdc++-v3/testsuite/20_util/variant/exception_safety.cc

## Purpose
This runtime test exercises a `std::variant` regression, ABI property, or conformance rule and validates the observable behavior with `VERIFY` checks or equivalent assertions.

## Important APIs/Data Structures
Primary headers: `<variant>`, `<vector>`, `<string>`, `<memory_resource>`, `<memory>`, `<functional>`, `<any>`, `<optional>`, `<testsuite_hooks.h>`. Local test data structures and helpers include structs `ThrowOnCopy, TriviallyCopyable, X`, functions/helpers `ThrowOnCopy, X, bad_emplace`. Key validation primitives: `VERIFY` from `<testsuite_hooks.h>`, `static_assert`. Notable standard types used here: `std::any`, `std::bad_alloc`, `std::function`, `std::get`, `std::in_place_type`, `std::initializer_list`, `std::is_same_v`, `std::is_trivially_copyable_v`, `std::monostate`, `std::optional`, `std::pmr`, `std::shared_ptr`.

## Control Flow
Execution is organized around `ThrowOnCopy()`, `X()`, `bad_emplace()`. The runtime path performs 40 `VERIFY` checks in addition to 1 `static_assert` checks. Notable flow features include 6 throw site(s), 8 catch block(s), 10 `emplace` call(s). The sequence explicitly checks exception transitions and whether `variant` preserves or loses the active alternative.

## Dependencies
The source depends on `<variant>`, `<vector>`, `<string>`, `<memory_resource>`, `<memory>`, `<functional>`, `<any>`, `<optional>`, `<testsuite_hooks.h>`. It is gated for c++17. `<testsuite_hooks.h>` supplies the libstdc++ `VERIFY` harness. Behavior is partially conditioned on `_GLIBCXX_USE_CXX11_ABI`, so ABI mode changes coverage.

## Integration Points
It exercises the interaction between `variant` and constructors, assignment, exceptions, hashing, constant initialization, or ABI-sensitive layout guarantees.

## Risks
Runtime tests can miss template-edge cases that compile-only negative coverage would catch, especially for cv/ref qualification and overload ranking. Exception-safety tests depend on carefully constructed throwing paths; small helper-type changes can accidentally stop exercising the intended branch. Allocator and PMR tests can be sensitive to alignment, chunk sizing, and upstream-resource bookkeeping differences across targets.

## Test/Build Signals
The testsuite directive is `run` in c++17 mode. A pass requires the program to build and execute successfully under the harness. Runtime success is reported through `VERIFY` assertions from the testsuite hooks. Compile-time success is dominated by `static_assert` satisfaction.
