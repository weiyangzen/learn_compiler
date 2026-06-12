# Research: sources/llvm-project/bolt/unittests/Core/ClusteredRows.cpp

## Purpose
This gtest file validates `ClusteredRows` allocation, population, storage, and conversion to and from `SMLoc`.

## Important APIs/data structures
It uses `ClusteredRowsContainer`, `ClusteredRows`, `DebugLineTableRowRef`, `ArrayRef`, and LLVM `SMLoc`.

## Control flow
The fixture creates a fresh container per test. Tests allocate clustered rows of different sizes, populate them from vectors or arrays, inspect returned row arrays, compare pointer identity across allocations, and round-trip through `SMLoc`.

## Dependencies
It depends on BOLT `DebugData`, LLVM support location types, standard vectors, and gtest.

## Integration points
The tested API supports compact debug-line row grouping and storing cluster references in source locations.

## Risks
The tests assume `SMLoc` can safely encode and recover a `ClusteredRows *`; pointer lifetime is owned by the container.

## Test/build signals
Passing tests confirm sizes, data integrity, pointer uniqueness, and valid `SMLoc` round trips.
