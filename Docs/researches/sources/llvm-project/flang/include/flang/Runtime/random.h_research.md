# Research: sources/llvm-project/flang/include/flang/Runtime/random.h

## Purpose
Declares runtime support for Fortran random number intrinsic subroutines `RANDOM_INIT`, `RANDOM_NUMBER`, and `RANDOM_SEED`.

## Important APIs/Data Structures
- `RandomInit(bool repeatable, bool image_distinct)`.
- `RandomNumber(const Descriptor &harvest, const char *source, int line)`.
- `RandomSeedSize`, `RandomSeedPut`, `RandomSeedGet`, `RandomSeedDefaultPut`, and dispatching `RandomSeed`.
- `Descriptor` represents harvest arrays/scalars and optional seed arguments.

## Control Flow
Lowering calls specialized `RANDOM_SEED` entry points when optional argument presence is known, or calls `RandomSeed` to dispatch at runtime. `RandomNumber` fills the harvest descriptor. `RandomInit` configures repeatability and image distinctness.

## Dependencies
Includes `entry-names.h` and `<cstdint>`.

## Integration Points
Used by intrinsic lowering and image-aware random initialization. It interacts with descriptor handling for scalar/array harvest and seed buffers.

## Risks
Random seed size and data representation must remain stable enough for `GET`/`PUT` semantics. Optional argument exclusivity is a Fortran rule; runtime dispatch must handle cases lowering cannot resolve. Parallel image distinctness and repeatability can be hard to validate.

## Test/Build Signals
Tests should cover repeatable initialization, image-distinct behavior where available, scalar and array harvest, seed size queries, put/get round trips, default seed reset, and runtime dispatch for optional arguments.
