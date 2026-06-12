# Research: sources/llvm-project/libcxx/test/std/depr/depr.lib.binders/depr.lib.bind.2nd/bind2nd.depr_in_cxx11.verify.cpp

## Purpose
This diagnostic verification test documents a negative libc++ conformance case for deprecated binder adaptors. It checks `bind2nd` binding behavior or deprecation diagnostics; success is compiler or clang-verify rejection rather than executing `main`.

## Important APIs/Data Structures
- Commented synopsis/API under test: `<functional>`; `bind2nd`.
- Important visible symbols/data structures include `std::bind2nd`.
- Local helper/test functions include `f`.
- Expected diagnostics include `'bind2nd<test_func, int>' is deprecated`.

## Control Flow
The compiler drives the control flow: the test forms deprecated or removed API uses and clang-verify matches the annotated diagnostics. There is no successful runtime path expected from the annotated statements.

## Dependencies
The file depends on standard/library headers `<functional>` and local test support headers `"../test_func.h"`.

## Integration Points
Integrated into libc++ `test/std` under `depr/depr.lib.binders/depr.lib.bind.2nd`. The suffix (`pass`, `compile.pass`, `verify`, or `compile.fail`) defines whether lit runs the binary, only compiles it, verifies diagnostics, or expects compilation failure.

## Risks
Diagnostic tests can become stale if wording, availability macros, or standard-mode gates change. Legacy function adaptors depend on old nested typedef conventions and removed APIs, making standard-version gating a common failure point.

## Test/Build Signals
Lit annotations: `UNSUPPORTED: c++03`; `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX17_REMOVED_BINDERS`. Success means clang verify matches all `expected-*` diagnostics.
