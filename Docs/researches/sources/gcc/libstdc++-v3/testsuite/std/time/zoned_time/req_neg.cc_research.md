# Research: sources/gcc/libstdc++-v3/testsuite/std/time/zoned_time/req_neg.cc

## Purpose
This compile-only libstdc++ testsuite file targets `std::chrono::zoned_time`. The single declaration is expected to fail compilation so that constrained `zoned_time` duration requirements stay enforced. Expected compile failures are annotated with DejaGNU diagnostic markers.

## Important APIs/Data Structures
- Primary surface used here: `std::chrono::zoned_time`, `std::chrono`, `std::chrono::year`.
- The file relies mostly on standard-library entities and test harness helpers, with little or no custom local scaffolding.
- Assertion style: 0 `static_assert` check(s), 0 `VERIFY` check(s), 2 expected error marker(s), and 0 expected warning marker(s) detected in the source.

## Control Flow
- There is no meaningful runtime path; the compiler is the test harness for this file.
- Coverage comes from declarations, template instantiations, or intentionally ill-formed statements that must be accepted or rejected at compile time.

## Dependencies
- Headers: `<chrono>`.
- DejaGNU/build directives: `{ dg-do compile { target c++20 } }`; `{ dg-require-effective-target cxx11_abi }`; `std::chrono::zoned_time<std::chrono::year> z; // { dg-error "here" }`; `{ dg-error "static assertion failed" "" { target *-*-* } 0 }`; `{ dg-prune-output "common_type" }`.

## Integration Points

## Risks
- Negative tests depend on precise rejection behavior and occasionally pruned diagnostics, so harmless implementation refactors can still force testcase updates.

## Test/Build Signals
- Mode: `compile-only`.
- Diagnostics: 2 expected error marker(s).
