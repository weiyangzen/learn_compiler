# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/subtract_with_carry_engine/operators/inequal.cc

## Purpose
- This file tests the C++ random library components under test through the scenario encoded in `inequal.cc`. It is a runtime comparison test that checks equality and inequality across matching and non-matching states.

## Important APIs/Data Structures
- Primary interfaces: `std::subtract_with_carry_engine<unsigned`.
- Assertion/diagnostic hooks: `VERIFY`.
- Harness directives set the test mode: `{ dg-do run { target c++11 } } and { dg-require-cstdint "" }`.

## Control Flow
- Execution is organized around `test01`, with `main` invoking those helpers in sequence.
- The scenario constructs equal and unequal instances and checks both the positive and negated operator forms.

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
