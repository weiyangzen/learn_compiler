# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/uniform_real_distribution/operators/gencanon.cc

## Purpose
- This file tests the C++ random library components under test through the scenario encoded in `gencanon.cc`. It is a runtime conformance check with a narrow scenario and explicit assertions on the observable result.

## Important APIs/Data Structures
- Primary interfaces: `std::uint64_t, std::mt19937, std::mt19937::operator, std::floor, std::array<int, std::generate_canonical<T, std::sqrt, and std::numeric_limits<T>::is_iec559`.
- Assertion/diagnostic hooks: `VERIFY and static_assert`.
- Harness directives set the test mode: `{ dg-do run { target { c++11 && { ! simulator } } } }, { dg-skip-if "requires new impl" { *-*-* } { -D_GLIBCXX_USE_OLD_GENERATE_CANONICAL -D_GLIBCXX_USE_OLD_GENERATE_CANONICAL=1 } }, and { dg-additional-options -fexcess-precision=standard }`.

## Control Flow
- Execution is organized around `test_2p32, test_10p6, test_2p31m1, min, max, operator, local_rng, ifloor, and run_generator`, with `main` invoking those helpers in sequence.
- Iteration pattern: the file uses loops to accumulate confidence beyond a one-shot assertion.

## Dependencies
- Direct headers: `random, limits, type_traits, cmath, testsuite_hooks.h, and array`.
- Testsuite support headers: `testsuite_hooks.h` provide `VERIFY`, iterator wrappers, common-type probes, or distribution-test helpers depending on the file.
- Quad-precision tests additionally depend on `__float128` support and the target-specific options that enable it.

## Integration Points
- The file exercises the boundary between libstdc++ random engines/distributions and surrounding support such as streams, traits, or the testsuite probability helpers.

## Risks
- The scenario is intentionally narrow, so passing it does not prove broader correctness beyond the seeded values, parameters, or file modes chosen here.

## Test/Build Signals
- dg directives: `{ dg-do run { target { c++11 && { ! simulator } } } }, { dg-skip-if "requires new impl" { *-*-* } { -D_GLIBCXX_USE_OLD_GENERATE_CANONICAL -D_GLIBCXX_USE_OLD_GENERATE_CANONICAL=1 } }, and { dg-additional-options -fexcess-precision=standard }`.
- Pass/fail is driven by the runtime path, usually through `VERIFY` assertions or by completing the encoded scenario without unexpected failure.
