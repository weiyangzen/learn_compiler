# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/uniform_real_distribution/operators/gencanon_eng_neg.cc

## Purpose
- This file tests the C++ random library components under test through the scenario encoded in `gencanon_eng_neg.cc`. It is a negative compile test that intentionally forms invalid code and uses dg annotations to require rejection at specific lines.

## Important APIs/Data Structures
- Primary interfaces: `std::uint64_t, std::mt19937_64>, std::uniform_int_distribution<result_type>, std::generate_canonical<Real, and std::__detail::_Select_uint_least_t`.
- Harness directives set the test mode: `{ dg-do compile { target { c++11 } } }, { dg-require-effective-target __float128 }, { dg-require-effective-target base_quadfloat_support }, and { dg-add-options __float128 }`.

## Control Flow
- Execution is organized around `test_non_pow2, test_pow2, min, max, trimmed_engine, and operator`, with `main` invoking those helpers in sequence.
- No executable success path is expected; the intended control-flow endpoint is compile-time rejection at annotated sites.

## Dependencies
- Direct headers: `random and cstdint`.
- Quad-precision tests additionally depend on `__float128` support and the target-specific options that enable it.

## Integration Points
- The file exercises the boundary between libstdc++ random engines/distributions and surrounding support such as streams, traits, or the testsuite probability helpers.

## Risks
- Negative tests are tied to constraint and substitution structure, so implementation refactors can legitimately move failure points or diagnostic phrasing.
- Because this file encodes an expected failure mode, hardening-policy changes may require updating the expectation even if the library is improving.

## Test/Build Signals
- dg directives: `{ dg-do compile { target { c++11 } } }, { dg-require-effective-target __float128 }, { dg-require-effective-target base_quadfloat_support }, and { dg-add-options __float128 }`.
- The build signal is rejection at the annotated lines, optionally stabilized by prune-output directives for noisy diagnostics.
