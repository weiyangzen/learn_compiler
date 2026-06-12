# Research: sources/llvm-project/libcxx/test/std/depr/depr.function.objects/depr.base/binary_function.depr.verify.cpp

## Purpose
This diagnostic verification test documents a negative libc++ conformance case for deprecated function object base classes. It checks `binary_function.depr` typedef compatibility or deprecation diagnostics; success is compiler or clang-verify rejection rather than executing `main`.

## Important APIs/Data Structures
- Commented synopsis/API under test: `<functional>`; `binary_function was removed in C++17`.
- Important visible symbols/data structures include `std::binary_function`.
- Expected diagnostics include `'binary_function<int, int, int>' is deprecated`.

## Control Flow
The compiler drives the control flow: the test forms deprecated or removed API uses and clang-verify matches the annotated diagnostics. There is no successful runtime path expected from the annotated statements.

## Dependencies
The file depends on standard/library headers `<functional>`.

## Integration Points
Integrated into libc++ `test/std` under `depr/depr.function.objects/depr.base`. The suffix (`pass`, `compile.pass`, `verify`, or `compile.fail`) defines whether lit runs the binary, only compiles it, verifies diagnostics, or expects compilation failure.

## Risks
Diagnostic tests can become stale if wording, availability macros, or standard-mode gates change. Legacy function adaptors depend on old nested typedef conventions and removed APIs, making standard-version gating a common failure point.

## Test/Build Signals
Lit annotations: `REQUIRES: c++11 || c++14`. Success means clang verify matches all `expected-*` diagnostics.
