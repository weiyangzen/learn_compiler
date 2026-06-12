# Research: sources/llvm-project/libcxx/test/std/depr/depr.atomics/depr.atomics.nonmembers/atomic_init.depr_in_cxx20.verify.cpp

## Purpose
This diagnostic verification test documents a negative libc++ conformance case for deprecated atomic nonmember APIs. It verifies `std::atomic_init` deprecation diagnostics in C++20 and later; success is compiler or clang-verify rejection rather than executing `main`.

## Important APIs/Data Structures
- Commented synopsis/API under test: `<atomic>`; `atomic_init`.
- Important visible symbols/data structures include `std::atomic_init`.
- Local helper/test functions include `test`.
- Expected diagnostics include `'atomic_init<int>' is deprecated`; `'atomic_init<int>' is deprecated`.

## Control Flow
The compiler drives the control flow: the test forms deprecated or removed API uses and clang-verify matches the annotated diagnostics. There is no successful runtime path expected from the annotated statements.

## Dependencies
The file depends on standard/library headers `<atomic>`.

## Integration Points
Integrated into libc++ `test/std` under `depr/depr.atomics/depr.atomics.nonmembers`. The suffix (`pass`, `compile.pass`, `verify`, or `compile.fail`) defines whether lit runs the binary, only compiles it, verifies diagnostics, or expects compilation failure.

## Risks
Diagnostic tests can become stale if wording, availability macros, or standard-mode gates change.

## Test/Build Signals
Lit annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17`. Success means clang verify matches all `expected-*` diagnostics.
