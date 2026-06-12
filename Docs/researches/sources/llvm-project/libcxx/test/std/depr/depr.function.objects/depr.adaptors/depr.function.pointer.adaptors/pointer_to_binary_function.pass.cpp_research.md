# Research: sources/llvm-project/libcxx/test/std/depr/depr.function.objects/depr.adaptors/depr.function.pointer.adaptors/pointer_to_binary_function.pass.cpp

## Purpose
This runtime conformance test documents runtime libc++ conformance for deprecated pointer function adaptors. It checks `pointer_to_binary_function` wrapper behavior or removal in C++17-and-newer modes using assertions, static assertions, small fixtures, and standard lit annotations.

## Important APIs/Data Structures
- Commented synopsis/API under test: `<functional>`.
- Important visible symbols/data structures include `std::pointer_to_binary_function`, `std::binary_function`, `assert / NDEBUG behavior`.
- Local helper/test functions include `binary_f`.
- Representative checks include `(std::is_base_of<std::binary_function<int, short, double>, F>::value), ""`.

## Control Flow
The flow consists of helper functions `binary_f`, `main` that constructs fixtures/spans/streams and invokes the checks, assertion or static-assert checkpoints such as `(std::is_base_of<std::binary_function<int, short, double>, F>::value), ""`.

## Dependencies
The file depends on standard/library headers `<functional>`, `<type_traits>`, `<cassert>` and local test support headers `"test_macros.h"`.

## Integration Points
Integrated into libc++ `test/std` under `depr/depr.function.objects/depr.adaptors/depr.function.pointer.adaptors`. The suffix (`pass`, `compile.pass`, `verify`, or `compile.fail`) defines whether lit runs the binary, only compiles it, verifies diagnostics, or expects compilation failure.

## Risks
Legacy function adaptors depend on old nested typedef conventions and removed APIs, making standard-version gating a common failure point.

## Test/Build Signals
Lit annotations: `REQUIRES: c++03 || c++11 || c++14`; `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS`. Success means the test compiles, runs, and all runtime/compile-time checks pass. The source includes `static_assert` coverage. The source includes runtime `assert` coverage.
