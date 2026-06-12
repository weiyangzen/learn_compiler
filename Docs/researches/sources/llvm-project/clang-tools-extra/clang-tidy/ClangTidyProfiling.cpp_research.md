# Research: sources/llvm-project/clang-tools-extra/clang-tidy/ClangTidyProfiling.cpp

## Purpose
`ClangTidyProfiling.cpp` implements collection output for per-check timing records.

## Important APIs/Data Structures
Important APIs are `ClangTidyProfiling::StorageParams`, `printUserFriendlyTable()`, `printAsJSON()`, `storeProfileData()`, constructor overloads, destructor behavior, and the public `Records` string map declared in the header.

## Control Flow
When profiling is enabled, `MatchFinder` writes `TimeRecord`s into `Records`. On destruction, this file creates an LLVM `TimerGroup` over those records. Without storage parameters it prints a human-readable table to stderr; with storage parameters it creates output directories and writes JSON containing source file, timestamp, and profile values.

## Dependencies
It depends on LLVM timers, chrono formatting, JSON output, filesystem directory creation, path manipulation, and raw streams.

## Integration Points
It integrates with `ClangTidyASTConsumerFactory`, which attaches `Profiling->Records` to `MatchFinderOptions::CheckProfiling`, and with context profile storage options.

## Risks
Output happens in the destructor, so lifetime ordering matters; `ClangTidyASTConsumer` deliberately destroys the finder before profiling. File names are timestamp plus input filename and depend on filesystem creation success.

## Test/Build Signals
Test signals include stderr table output when no storage prefix is set, JSON file creation when storage is set, valid JSON keys `file`, `timestamp`, and `profile`, and no lost timing records after AST consumer teardown.

