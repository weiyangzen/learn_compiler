# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/student_t_distribution/cons/parms.cc

## Purpose
- This file tests the C++ random library components under test through the scenario encoded in `parms.cc`. It is a runtime behavior test for construction, state transitions, or filebuf side effects.

## Important APIs/Data Structures
- Primary interfaces: `std::student_t_distribution<>, std::student_t_distribution<>::result_type, std::numeric_limits<result_type>::lowest, std::numeric_limits<result_type>::max, and std::student_t_distribution<>::param_type`.
- Assertion/diagnostic hooks: `VERIFY`.
- Harness directives set the test mode: `{ dg-do run { target c++11 } } and { dg-require-cstdint "" }`.

## Control Flow
- Execution is organized around `test01 and test02`, with `main` invoking those helpers in sequence.

## Dependencies
- Direct headers: `random and testsuite_hooks.h`.
- Testsuite support headers: `testsuite_hooks.h` provide `VERIFY`, iterator wrappers, common-type probes, or distribution-test helpers depending on the file.

## Integration Points
- The file exercises the boundary between libstdc++ random engines/distributions and surrounding support such as streams, traits, or the testsuite probability helpers.

## Risks
- The scenario is intentionally narrow, so passing it does not prove broader correctness beyond the seeded values, parameters, or file modes chosen here.

## Test/Build Signals
- dg directives: `{ dg-do run { target c++11 } } and { dg-require-cstdint "" }`.
- Pass/fail is driven by the runtime path, usually through `VERIFY` assertions or by completing the encoded scenario without unexpected failure.
