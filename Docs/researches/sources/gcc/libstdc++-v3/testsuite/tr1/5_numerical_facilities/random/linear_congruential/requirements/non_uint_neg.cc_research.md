# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/random/linear_congruential/requirements/non_uint_neg.cc

_Specification anchor in source: 5.1.4.1 class template linear_congruential [tr.rand.eng.lcong]_

## Purpose
This file is a negative compile test for `std::tr1::linear_congruential`. It verifies that an invalid non-integer `IntType` template argument (`double`) is rejected when concept checks are enabled.

## Important APIs/Data Structures
- The invalid declaration is `std::tr1::linear_congruential<double, 48271, 0, 2147483647> x;`.
- The build uses `_GLIBCXX_CONCEPT_CHECKS` to force the constraint diagnostics that the test expects.
- Expected diagnostics are encoded with `dg-error` directives for pre-C++20 and C++20 targets separately.

## Control Flow
- There is no function body or runtime path.
- The file simply attempts to instantiate an invalid global variable declaration.
- The testsuite passes only if compilation fails with the expected diagnostic text on the annotated line.

## Dependencies
- Depends on `<tr1/random>` for the template declaration being intentionally misused.
- Relies on the GCC testsuite `dg-error` mechanism to turn a compile failure into a passing negative test.

## Integration Points
- Acts as the constraint-enforcement counterpart to the positive constructor and typedef tests for `linear_congruential`.
- Covers the libstdc++ concept-checking path rather than runtime behavior.

## Risks
- The test is tied to expected diagnostic strings, so wording-only compiler changes can require updates even when semantics are unchanged.
- It checks one invalid type category; other malformed template arguments would need separate negative tests.

## Test/Build Signals
- Contains `dg-do compile` plus `dg-options "-D_GLIBCXX_CONCEPT_CHECKS"`.
- Two `dg-error` directives encode version-specific expected diagnostics, making failure-to-fail a test regression.
