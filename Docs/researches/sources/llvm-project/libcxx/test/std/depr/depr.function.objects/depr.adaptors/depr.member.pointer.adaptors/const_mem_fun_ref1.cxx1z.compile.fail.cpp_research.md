# Research: sources/llvm-project/libcxx/test/std/depr/depr.function.objects/depr.adaptors/depr.member.pointer.adaptors/const_mem_fun_ref1.cxx1z.compile.fail.cpp

## Purpose
This negative compile test documents a negative libc++ conformance case for deprecated member pointer adaptors. It checks `const_mem_fun_ref1.cxx1z` member-function wrapper behavior or removal in C++17-and-newer modes; success is compiler or clang-verify rejection rather than executing `main`.

## Important APIs/Data Structures
- Commented synopsis/API under test: `<functional>`.
- Important visible symbols/data structures include `std::mem_fun`, `std::mem_fun_ref`, `A`, `assert / NDEBUG behavior`.
- Local helper/test functions include `a1`, `a2`, `a3`, `a4`.
- Representative checks include `std::mem_fun_ref(&A::a4)(a, 6) == 5`.

## Control Flow
The source intentionally forms an invalid legacy API use. The test passes when compilation fails in the configured language mode, so runtime control flow is irrelevant.

## Dependencies
The file depends on standard/library headers `<functional>`, `<cassert>` and local test support headers `"test_macros.h"`.

## Integration Points
Integrated into libc++ `test/std` under `depr/depr.function.objects/depr.adaptors/depr.member.pointer.adaptors`. The suffix (`pass`, `compile.pass`, `verify`, or `compile.fail`) defines whether lit runs the binary, only compiles it, verifies diagnostics, or expects compilation failure.

## Risks
Diagnostic tests can become stale if wording, availability macros, or standard-mode gates change. Legacy function adaptors depend on old nested typedef conventions and removed APIs, making standard-version gating a common failure point.

## Test/Build Signals
Lit annotations: `UNSUPPORTED: c++03, c++11, c++14`; `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS`. Success means the compiler rejects the source as expected. The source includes runtime `assert` coverage.
