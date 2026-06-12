# Research: sources/llvm-project/flang-rt/unittests/Runtime/Ragged.cpp

## Purpose
This compact test verifies allocation and deallocation of the runtime ragged-array header API.

## Important APIs/data structures
The main data structure is `RaggedArrayHeader`, which stores a buffer pointer, an extent pointer, and flags. Runtime C-style entry points are `_FortranARaggedArrayAllocate` and `_FortranARaggedArrayDeallocate`.

## Control flow
The test allocates an extents array for rank two, calls the allocation API with element size 32 and non-polymorphic flag state, verifies header fields and flags, then deallocates and checks that flags are cleared.

## Dependencies
Dependencies include `flang/Runtime/ragged.h`, gtest, and C allocation through `malloc`.

## Integration points
The test exercises the runtime ABI for ragged arrays rather than descriptor-based arrays. It checks that caller-provided extent storage is retained and rank/polymorphic state are encoded into flags.

## Risks
Manual memory ownership is the main risk. The test does not explicitly free the separately allocated `extents` pointer after deallocation, so the expected ownership model must be understood from the ragged API. Flag bit layout changes would require expectation updates.

## Test/build signals
Passing the test shows that ragged allocation returns usable header state and deallocation resets the header flags. Failures indicate allocation, header field, or flag encoding regressions.
