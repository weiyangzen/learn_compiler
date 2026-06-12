# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/uniform_int_distribution/operators/values.cc

## Purpose
- This file tests the C++ random library components under test through the scenario encoded in `values.cc`. It is a runtime distribution-shape test that samples generated values and compares them against an expected probability law.

## Important APIs/Data Structures
- Primary interfaces: `std::mt19937, std::uniform_int_distribution<>, and std::bind`.
- Harness directives set the test mode: `{ dg-do run { target c++11 } }, { dg-require-cstdint "" }, and { dg-additional-options "-DSIMULATOR_TEST" { target simulator } }`.

## Control Flow
- Execution is organized around `test01`, with `main` invoking those helpers in sequence.

## Dependencies
- Direct headers: `random, functional, and testsuite_random.h`.
- Testsuite support headers: `testsuite_random.h` provide `VERIFY`, iterator wrappers, common-type probes, or distribution-test helpers depending on the file.

## Integration Points
- The file exercises the boundary between libstdc++ random engines/distributions and surrounding support such as streams, traits, or the testsuite probability helpers.

## Risks
- The scenario is intentionally narrow, so passing it does not prove broader correctness beyond the seeded values, parameters, or file modes chosen here.
- Sampling-based checks can be sensitive to runtime budget and simulator constraints, which is why the source already varies harness arguments for simulator targets.

## Test/Build Signals
- dg directives: `{ dg-do run { target c++11 } }, { dg-require-cstdint "" }, and { dg-additional-options "-DSIMULATOR_TEST" { target simulator } }`.
- Pass/fail is driven by the runtime path, usually through `VERIFY` assertions or by completing the encoded scenario without unexpected failure.
