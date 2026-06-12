# Research: sources/gcc/libstdc++-v3/testsuite/tr1/2_general_utilities/shared_ptr/assign/auto_ptr_neg.cc

## Purpose
This compile-only libstdc++ testsuite file targets TR1 `shared_ptr` assignment semantics. It is a negative compile test intended to reject an invalid TR1 `shared_ptr` operation or conversion. Expected compile failures are annotated with DejaGNU diagnostic markers.

## Important APIs/Data Structures
- Primary surface used here: `std::tr1::shared_ptr`, `std::tr1::weak_ptr`, `std::tr1::bad_weak_ptr`, `std::tr1`, `std::auto_ptr`.
- Local scaffolding includes `A`, `B`, `shared_ptr`.
- Assertion style: 0 `static_assert` check(s), 0 `VERIFY` check(s), 1 expected error marker(s), and 1 expected warning marker(s) detected in the source.

## Control Flow
- There is no meaningful runtime path; the compiler is the test harness for this file.
- Coverage comes from declarations, template instantiations, or intentionally ill-formed statements that must be accepted or rejected at compile time.

## Dependencies
- Headers: `<tr1/memory>`, `<testsuite_hooks.h>`.
- DejaGNU/build directives: `{ dg-do compile }`; `{ dg-add-options using-deprecated }`; `{ dg-warning "auto_ptr. is deprecated" "" { target c++11 } 0 }`; `a = b;                      // { dg-error "here" }`; `{ dg-prune-output "cannot convert" }`.

## Integration Points
- Uses the libstdc++ testsuite hook layer, primarily `VERIFY`, for behavioral assertions.

## Risks
- Negative tests depend on precise rejection behavior and occasionally pruned diagnostics, so harmless implementation refactors can still force testcase updates.

## Test/Build Signals
- Mode: `compile-only`.
- Diagnostics: 1 expected error marker(s), 1 expected warning marker(s).
