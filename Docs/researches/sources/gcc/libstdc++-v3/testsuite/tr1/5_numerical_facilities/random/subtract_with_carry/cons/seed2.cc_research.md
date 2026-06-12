# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/random/subtract_with_carry/cons/seed2.cc

_Specification anchor in source: 5.1.4.3 class template subtract_with_carry [tr.rand.eng.sub]_

## Purpose
This file is a run-time conformance test for TR1 `subtract_with_carry<unsigned long, (1UL << 24), 10, 24>` engine, focused on fundamental-type seed constructor acceptance. It exercises the constructor form named by the path and checks either the published range/first value or simply that the overload is accepted.

## Important APIs/Data Structures
- Primary type under test: TR1 `subtract_with_carry<unsigned long, (1UL << 24), 10, 24>` engine.
- A local `fundamental non-integral` seed variable is passed to the constructor.
- The overload being checked is the seed constructor rather than default construction.
- The program relies on successful construction; there are no postconditions beyond viability.

## Control Flow
- `test01` declares a seed variable and constructs the engine from it.
- The source performs no `VERIFY` checks after construction.
- Passing the test therefore means the overload exists and accepts the source seed category used in the file.

## Dependencies
- Depends on `<tr1/random>` for the TR1 random engine/distribution declarations.
- Uses `testsuite_hooks.h` for the `VERIFY` assertion macro in runtime cases.

## Integration Points
- Connects directly to the `<tr1/random>` API surface that libstdc++ publishes for TR1 consumers.
- Acts as one member of a broader constructor test matrix; comparison, serialization, constants, and predefined-sequence tests live in neighboring files.

## Risks
- These files do not inspect the resulting state or generated sequence.
- Silent narrowing or altered seed-normalization rules could still pass if construction remains well-formed.

## Test/Build Signals
- Build mode inferred from the file body: run-time.
- No explicit `dg-do` directive is present; the file carries a normal `main`-based runtime shape.
