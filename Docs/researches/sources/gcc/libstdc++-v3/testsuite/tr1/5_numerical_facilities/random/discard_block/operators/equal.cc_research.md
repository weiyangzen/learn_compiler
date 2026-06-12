# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/random/discard_block/operators/equal.cc

_Specification anchor in source: 5.1.4.5 class template discard_block [tr.rand.eng.disc]_

## Purpose
This file is a runtime equality-semantics test for TR1 `discard_block<subtract_with_carry<long, (1 << 24), 10, 24>, 389, 24>` adaptor. It checks that two default-constructed objects compare equal before and after they are advanced in lockstep.

## Important APIs/Data Structures
- Primary type under test: TR1 `discard_block<subtract_with_carry<long, (1 << 24), 10, 24>, 389, 24>` adaptor.
- `operator==` on the target engine/adaptor type.
- `operator()` to advance both objects through identical state transitions.
- `VERIFY` to assert pre- and post-advance equality.

## Control Flow
- `test01` constructs two objects `u` and `v` with identical initial state.
- It first checks `u == v`, then advances both objects in a loop of 100 iterations.
- A second equality assertion confirms that synchronized state evolution preserves equality.

## Dependencies
- Depends on `<tr1/random>` for the engine or adaptor type under test.
- Uses `testsuite_hooks.h` for `VERIFY` assertions.
- No extra I/O dependency is needed beyond the random header and testsuite hooks.

## Integration Points
- Exercises operator contracts that user code relies on for comparing or persisting random engines.
- Complements constructor and constant tests in adjacent files so the family is covered across state creation, observation, and persistence.

## Risks
- The test checks only one synchronization pattern: identical starts and identical stepping.
- It will not catch cases where equality breaks after serialization, copy operations, or non-lockstep use.

## Test/Build Signals
- The file is shaped as a standalone runtime test with `main` and `VERIFY` assertions.
- There is no explicit `dg-do` directive, so the default testsuite behavior is to compile and run it as a normal execution test.
