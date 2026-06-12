# Research: sources/llvm-project/bolt/unittests/Core/MemoryMaps.cpp

## Purpose
This gtest file checks how `DataAggregator` handles perf memory-map events for binaries with multiple text segments.

## Important APIs/data structures
The fixture `MemoryMapsTester` creates a target-specific `BinaryContext`; tests manipulate `opts::ReadPerfEvents`, `SegmentMapInfo`, `SegmentInfo`, `DataAggregator`, and `BinaryMMapInfo`.

## Control flow
Each test injects synthetic `PERF_RECORD_MMAP2` lines, populates binary segment metadata, sets the binary filename, and runs `DA.preprocessProfile`. One test checks aggregate mapping size; another expects debug death on mismatched base addresses.

## Dependencies
It depends on LLVM target and object initialization, BOLT profile `DataAggregator`, command-line option globals, and gtest error/death helpers.

## Integration points
These tests cover perf2bolt preprocessing for binaries with several executable mappings, a key input to profile address normalization.

## Risks
Global `opts::ReadPerfEvents` is mutated. Debug-death behavior may depend on assertions being enabled.

## Test/build signals
Expected signals are a computed mmap size of `0xb1d0000` for compatible mappings and a debug assertion for mismatched base addresses.
