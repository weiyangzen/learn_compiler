# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/random/mersenne_twister/operators/not_equal.cc

_Specification anchor in source: 5.1.4.2 class template mersenne_twister [tr.rand.eng.mers]_

## Purpose
This file is a runtime inequality test for TR1 `mersenne_twister<unsigned long, 32, 624, 397, 31, 0x9908b0dful, 11, 7, 0x9d2c5680ul, 15, 0xefc60000ul, 18>` engine. It verifies that distinct seeds or states produce an observable `operator!=` result.

## Important APIs/Data Structures
- Primary type under test: TR1 `mersenne_twister<unsigned long, 32, 624, 397, 31, 0x9908b0dful, 11, 7, 0x9d2c5680ul, 15, 0xefc60000ul, 18>` engine.
- `operator!=` on the target engine/adaptor type.
- Seeded constructors or differing initial states to create distinguishable objects.
- `VERIFY` to assert the negative-comparison contract.

## Control Flow
- `test01` constructs two objects whose states differ immediately, usually by using different seeds.
- It performs a single `VERIFY` check on `u != v` or its logical equivalent.
- The test ends after confirming that unequal state is surfaced by the comparison operator.

## Dependencies
- Depends on `<tr1/random>` for the engine or adaptor type under test.
- Uses `testsuite_hooks.h` for `VERIFY` assertions.
- No extra I/O dependency is needed beyond the random header and testsuite hooks.

## Integration Points
- Exercises operator contracts that user code relies on for comparing or persisting random engines.
- Complements constructor and constant tests in adjacent files so the family is covered across state creation, observation, and persistence.

## Risks
- The test does not inspect which internal field differs, only the observable comparison result.
- It covers an obvious unequal-state case, not subtle near-equal or serialized states.

## Test/Build Signals
- The file is shaped as a standalone runtime test with `main` and `VERIFY` assertions.
- There is no explicit `dg-do` directive, so the default testsuite behavior is to compile and run it as a normal execution test.
