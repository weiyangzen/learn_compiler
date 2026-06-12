# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/stats_test.cpp

## Purpose
This file validates Scudo local and global statistics counters.

## Important APIs/Data Structures
The tested types are `scudo::LocalStats` and `scudo::GlobalStats`, with `StatCount`, `StatType`, and `StatAllocated`. APIs include `init`, `get`, `add`, `sub`, `set`, `link`, and `unlink`.

## Control Flow
`LocalStats` initializes counters to zero, then adds, subtracts, and sets `StatAllocated`. `GlobalStats` initializes global counters, links a local stats object, accumulates one value in every local counter, reads merged counters through `get`, then unlinks and verifies the values were moved into global storage.

## Dependencies
The file includes `stats.h` and the shared unit test shim.

## Integration Points
Allocator components report mapped, allocated, freed, and other accounting through these stats objects. Combined, primary, and secondary tests print stats on failure, relying on this accounting layer.

## Risks
The tests cover basic arithmetic and link/unlink transfer, but not concurrent stats updates, overflow, or multiple local stats objects with mixed values.

## Test/Build Signals
Passing tests confirm zero initialization, counter mutation, global aggregation, and unlink preservation. Any failure indicates stats reporting in allocator diagnostics may also be unreliable.
