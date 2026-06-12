# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/lcm/lcm_neg.cc

## Purpose
- This file is a libstdc++ testsuite case for `std::lcm`. It is a negative compile test for invalid `std::lcm` argument categories and diagnostic coverage. It also serves as regression coverage for defect or bug IDs 96286.

## Important APIs/Data Structures
- Primary headers under test: <numeric>.
- Key standard-library symbols exercised: std::lcm.

## Control Flow
- There is no successful runtime path by design. The file injects invalid expressions or declarations and relies on DejaGNU `dg-error` matching to prove the library rejects unsupported usage.

## Dependencies
- Direct includes: <numeric>.
- DejaGNU directives: // { dg-do compile { target c++17 } }, // { dg-error "must be integers" "" { target *-*-* } 0 }, // { dg-error "must not be bool" "" { target *-*-* } 0 }, // { dg-prune-output "deleted function" }, // { dg-prune-output "incomplete type .*make_unsigned" }, // { dg-prune-output "does not have integral type" }, // { dg-prune-output "non-integral type" }, // { dg-prune-output "invalid specialization" }.

## Integration Points
- Its main integration point is the DejaGNU-driven libstdc++ testsuite itself: the file probes a standard header contract and relies on the harness to classify pass or fail.

## Risks
- Negative tests are brittle against compiler diagnostic wording, source-location movement, and implementation-specific error cascades.
- Compile-only coverage confirms declaration shape and basic constant-expression behavior, but it cannot detect runtime semantic drift.

## Test/Build Signals
- Primary DejaGNU mode: `compile`.
- Directive summary: // { dg-do compile { target c++17 } }, // { dg-error "must be integers" "" { target *-*-* } 0 }, // { dg-error "must not be bool" "" { target *-*-* } 0 }, // { dg-prune-output "deleted function" }, // { dg-prune-output "incomplete type .*make_unsigned" }, // { dg-prune-output "does not have integral type" }, // { dg-prune-output "non-integral type" }, // { dg-prune-output "invalid specialization" }.
- Assertion surface: `0` VERIFY calls, `0` static assertions, `0` EXPECT-style checks, `21` expected diagnostic markers.
- Named functions present: test01.
