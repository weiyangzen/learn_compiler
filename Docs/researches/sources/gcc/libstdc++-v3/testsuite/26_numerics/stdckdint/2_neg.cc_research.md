# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/stdckdint/2_neg.cc

## Purpose
- This file tests the checked integer interfaces declared by <stdckdint.h> through the scenario encoded in `2_neg.cc`. It is a negative compile test that intentionally forms invalid code and uses dg annotations to require rejection at specific lines.

## Important APIs/Data Structures
- Primary interfaces: `::ckd_add, ::ckd_sub, and ::ckd_mul`.
- Harness directives set the test mode: `{ dg-do compile { target c++26 } }`.

## Control Flow
- Helper routines present in the translation unit: `test_add, test_sub, and test_mul`. They exist to instantiate or structure the test case even when no runtime entry point is required.
- No executable success path is expected; the intended control-flow endpoint is compile-time rejection at annotated sites.

## Dependencies
- Direct headers: `stdckdint.h`.

## Integration Points
- The file validates that the C checked-integer API remains callable, or rejectable, from C++ source with the intended type constraints.

## Risks
- Negative tests are tied to constraint and substitution structure, so implementation refactors can legitimately move failure points or diagnostic phrasing.
- Because this file encodes an expected failure mode, hardening-policy changes may require updating the expectation even if the library is improving.

## Test/Build Signals
- dg directives: `{ dg-do compile { target c++26 } }`.
- The build signal is rejection at the annotated lines, optionally stabilized by prune-output directives for noisy diagnostics.
