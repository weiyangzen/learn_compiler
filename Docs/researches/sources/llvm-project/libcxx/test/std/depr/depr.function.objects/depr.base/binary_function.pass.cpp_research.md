# Research: sources/llvm-project/libcxx/test/std/depr/depr.function.objects/depr.base/binary_function.pass.cpp

## Purpose
This runtime conformance test documents runtime libc++ conformance for deprecated function object base classes. It checks `binary_function` typedef compatibility or deprecation diagnostics using assertions, static assertions, small fixtures, and standard lit annotations.

## Important APIs/Data Structures
- Commented synopsis/API under test: `<functional>`; `binary_function was removed in C++17`.
- Important visible symbols/data structures include `std::binary_function`, `Arg1`, `Arg2`, `Result`, `binary_function`, `assert / NDEBUG behavior`.
- Representative checks include `(std::is_same<std::binary_function<int, unsigned, char>::first_argument_type, int>::value), ""`.

## Control Flow
The flow consists of `main` that constructs fixtures/spans/streams and invokes the checks, assertion or static-assert checkpoints such as `(std::is_same<std::binary_function<int, unsigned, char>::first_argument_type, int>::value), ""`.

## Dependencies
The file depends on standard/library headers `<functional>`, `<type_traits>` and local test support headers `"test_macros.h"`.

## Integration Points
Integrated into libc++ `test/std` under `depr/depr.function.objects/depr.base`. The suffix (`pass`, `compile.pass`, `verify`, or `compile.fail`) defines whether lit runs the binary, only compiles it, verifies diagnostics, or expects compilation failure.

## Risks
Legacy function adaptors depend on old nested typedef conventions and removed APIs, making standard-version gating a common failure point.

## Test/Build Signals
Lit annotations: `REQUIRES: c++03 || c++11 || c++14`; `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS`. Success means the test compiles, runs, and all runtime/compile-time checks pass. The source includes `static_assert` coverage. The source includes runtime `assert` coverage.
