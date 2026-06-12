# Research: sources/llvm-project/flang-rt/lib/runtime/random.cpp

## Purpose
`random.cpp` implements the Fortran random intrinsic subroutines `RANDOM_INIT`, `RANDOM_NUMBER`, and `RANDOM_SEED`.

## Important APIs/Data Structures
Global state consists of `Lock lock`, `Generator generator`, and `common::optional<GeneratedWord> nextValue`. Exported APIs are `RTNAME(RandomInit)`, `RTNAME(RandomNumber)`, `RTNAME(RandomSeedSize)`, `RTNAME(RandomSeedPut)`, `RTNAME(RandomSeedDefaultPut)`, `RTNAME(RandomSeedGet)`, and `RTNAME(RandomSeed)`. Generation delegates to `GenerateReal`, `GenerateUnsigned`, and `GetNextValue` from random templates.

## Control Flow
`RandomInit` seeds deterministically with zero or nondeterministically from clock/time. `RandomNumber` validates the harvest descriptor category and dispatches by real or unsigned kind. `RandomSeedSize` reports seed vector size one. `RandomSeedPut` reads the first integer seed element and seeds the generator. `RandomSeedGet` returns a generated word and records it in `nextValue`. `RandomSeed` enforces that at most one optional argument is present and dispatches accordingly.

## Dependencies
The file depends on random declarations/templates, descriptors, locks, terminator checks, float128 and integer helper headers, C++ type mapping, math/limits/memory headers, and time APIs.

## Integration Points
Compiler lowering for random intrinsic calls resolves to these APIs. Descriptor type/kind checks connect to the runtime descriptor system, while locking serializes access to shared generator state.

## Risks
The implementation has TODOs for multiple images/image-distinct seeding and some real kinds. Seed size is fixed at one word. Nondeterministic seeding depends on platform time APIs. Thread safety depends on every generator access staying within the critical section or random template helpers respecting the same global state.

## Test/Build Signals
Tests should cover repeatable and non-repeatable initialization, real kind 4/8/10 where supported, unsigned kind 1/2/4/8/16 where supported, `RANDOM_SEED` SIZE/PUT/GET exclusivity, unsupported kind crashes, and deterministic sequences after explicit seeding.
