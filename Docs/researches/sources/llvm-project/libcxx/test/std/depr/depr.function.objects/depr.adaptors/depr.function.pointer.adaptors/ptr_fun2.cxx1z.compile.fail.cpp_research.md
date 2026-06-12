# Research: sources/llvm-project/libcxx/test/std/depr/depr.function.objects/depr.adaptors/depr.function.pointer.adaptors/ptr_fun2.cxx1z.compile.fail.cpp

## Purpose
This negative compile test documents a negative libc++ conformance case for deprecated pointer function adaptors. It checks `ptr_fun2.cxx1z` wrapper behavior or removal in C++17-and-newer modes; success is compiler or clang-verify rejection rather than executing `main`.

## Important APIs/Data Structures
- Commented synopsis/API under test: `<functional>`.
- Important visible symbols/data structures include `std::ptr_fun`, `assert / NDEBUG behavior`.
- Local helper/test functions include `binary_f`.
- Representative checks include `std::ptr_fun(binary_f)(36, 27) == 9.75`.

## Control Flow
The source intentionally forms an invalid legacy API use. The test passes when compilation fails in the configured language mode, so runtime control flow is irrelevant.

## Dependencies
The file depends on standard/library headers `<functional>`, `<type_traits>`, `<cassert>` and local test support headers `"test_macros.h"`.

## Integration Points
Integrated into libc++ `test/std` under `depr/depr.function.objects/depr.adaptors/depr.function.pointer.adaptors`. The suffix (`pass`, `compile.pass`, `verify`, or `compile.fail`) defines whether lit runs the binary, only compiles it, verifies diagnostics, or expects compilation failure.

## Risks
Diagnostic tests can become stale if wording, availability macros, or standard-mode gates change. Legacy function adaptors depend on old nested typedef conventions and removed APIs, making standard-version gating a common failure point.

## Test/Build Signals
Lit annotations: `UNSUPPORTED: c++03, c++11, c++14`; `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS`. Success means the compiler rejects the source as expected. The source includes runtime `assert` coverage.
