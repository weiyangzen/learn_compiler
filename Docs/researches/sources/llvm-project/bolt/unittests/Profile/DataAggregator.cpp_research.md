# Research: sources/llvm-project/bolt/unittests/Profile/DataAggregator.cpp

## Purpose
This gtest file validates `DataAggregator` parsing behavior for build IDs, hex fields, and pre-aggregated LBR sample formats.

## Important APIs/data structures
It defines `PreAggregatedTestHelper` and `PreAggregatedX86TestHelper` with friend access to `DataAggregator` internals. Key structures are `DataAggregator::Trace`, `TakenBranchInfo`, `opts::ReadPreAggregated`, synthetic `BinaryContext`, and parsing buffer methods.

## Control flow
Build-ID tests set different parsing buffers and query `hasAllBuildIDs` and `getFileNameForBuildID`. Hex tests parse positive, full-width, and negative sentinel values. X86 tests initialize a context, parse lines beginning with `B`, `F`, `f`, `r`, `T`, or `R`, and compare collected traces and counts.

## Dependencies
It depends on BOLT profile internals, LLVM object/DWARF/target initialization, command-line option globals, and gtest.

## Integration points
The tests cover profile input paths used by `perf2bolt` and pre-aggregated profile ingestion.

## Risks
Tests use internal state and friend-like access, so refactors to parser internals can require test updates. Global `ReadPreAggregated` is modified in fixtures.

## Test/build signals
Expected signals are exact trace triplets and taken/mispred counts for each supported pre-aggregated line type.
