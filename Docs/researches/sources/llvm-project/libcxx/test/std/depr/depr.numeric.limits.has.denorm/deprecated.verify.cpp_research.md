# Research: sources/llvm-project/libcxx/test/std/depr/depr.numeric.limits.has.denorm/deprecated.verify.cpp

## Purpose
This diagnostic verification test documents a negative libc++ conformance case for deprecated numeric_limits member. It verifies deprecated `std::numeric_limits<T>::has_denorm` diagnostics; success is compiler or clang-verify rejection rather than executing `main`.

## Important APIs/Data Structures
- Important visible symbols/data structures include `std::numeric_limits`.
- Local helper/test functions include `func`.
- Expected diagnostics include `'has_denorm' is deprecated`; `'has_denorm_loss' is deprecated`; `'has_denorm' is deprecated`; `'has_denorm_loss' is deprecated`.

## Control Flow
The compiler drives the control flow: the test forms deprecated or removed API uses and clang-verify matches the annotated diagnostics. There is no successful runtime path expected from the annotated statements.

## Dependencies
The file depends on standard/library headers `<limits>` and local test support headers `"type_algorithms.h"`.

## Integration Points
Integrated into libc++ `test/std` under `depr/depr.numeric.limits.has.denorm`. The suffix (`pass`, `compile.pass`, `verify`, or `compile.fail`) defines whether lit runs the binary, only compiles it, verifies diagnostics, or expects compilation failure.

## Risks
Diagnostic tests can become stale if wording, availability macros, or standard-mode gates change.

## Test/Build Signals
Lit annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17, c++20`. Success means clang verify matches all `expected-*` diagnostics.
