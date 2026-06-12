# Research: sources/llvm-project/libcxx/test/std/depr/depr.lib.binders/depr.lib.binder.2nd/binder2nd.pass.cpp

## Purpose
This runtime conformance test documents runtime libc++ conformance for deprecated binder adaptors. It checks `binder2nd` binding behavior or deprecation diagnostics using assertions, static assertions, small fixtures, and standard lit annotations.

## Important APIs/Data Structures
- Commented synopsis/API under test: `<functional>`.
- Important visible symbols/data structures include `std::binder2nd`, `std::unary_function`, `Fn`, `binder2nd`, `test`, `assert / NDEBUG behavior`.
- Local helper/test functions include `do_test`.
- Representative checks include `op.id() == 3`.

## Control Flow
The flow consists of helper functions `do_test`, `main` that constructs fixtures/spans/streams and invokes the checks, assertion or static-assert checkpoints such as `op.id() == 3`.

## Dependencies
The file depends on standard/library headers `<functional>`, `<type_traits>`, `<cassert>` and local test support headers `"test_macros.h"`, `"../test_func.h"`.

## Integration Points
Integrated into libc++ `test/std` under `depr/depr.lib.binders/depr.lib.binder.2nd`. The suffix (`pass`, `compile.pass`, `verify`, or `compile.fail`) defines whether lit runs the binary, only compiles it, verifies diagnostics, or expects compilation failure.

## Risks
Legacy function adaptors depend on old nested typedef conventions and removed APIs, making standard-version gating a common failure point.

## Test/Build Signals
Lit annotations: `REQUIRES: c++03 || c++11 || c++14`; `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS`. Success means the test compiles, runs, and all runtime/compile-time checks pass. The source includes `static_assert` coverage. The source includes runtime `assert` coverage.
