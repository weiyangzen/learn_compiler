# Research: sources/llvm-project/bolt/unittests/Profile/PerfSpeEvents.cpp

## Purpose
This AArch64-only unit test validates parsing of Arm SPE branch events emitted in perf brstack format, including records with previous branch target information.

## Important APIs/data structures
The fixture `PerfSpeEventsTestHelper` initializes an AArch64 `BinaryContext`, uses `opts::ReadPerfEvents`, `opts::ArmSPE`, `DataAggregator::Trace`, `TakenBranchInfo`, `BinaryMMapInfo`, and helper methods for comparing expected samples.

## Control flow
Each test injects synthetic perf-script lines, inserts a pid mmap entry, calls `DataAggregator::parseBranchEvents`, and verifies aggregated traces. One case handles direct SPE branch records; another handles paired current-branch and previous-branch-target records.

## Dependencies
It depends on AArch64 availability, LLVM target/object/DWARF setup, BOLT `DataAggregator`, command-line option globals, and gtest.

## Integration points
The tests protect BOLT's Arm SPE-to-LBR compatibility path used by `perf2bolt -spe`.

## Risks
Parsing is string-format sensitive to perf brstack field order and flags. The tests mutate global `ArmSPE` and `ReadPerfEvents`.

## Test/build signals
Passing tests confirm expected trace counts, taken counts, and misprediction counts for pids `1234` and `4567`.
