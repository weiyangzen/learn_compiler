# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerFork.h

## Purpose
This header declares libFuzzer's experimental fork-mode entry point, which runs fuzzing jobs in subprocesses and merges their discoveries back into a corpus.

## Important APIs and Data Structures
The single public API is `FuzzWithFork(Random &Rand, const FuzzingOptions &Options, const std::vector<std::string> &Args, const std::vector<std::string> &CorpusDirs, int NumJobs)`.

## Control Flow
The header only declares the function. Its implementation receives the random source, options, original command arguments, corpus directories, and number of parallel jobs, then owns the subprocess orchestration flow.

## Dependencies
It depends on `FuzzerDefs.h`, `FuzzerOptions.h`, `FuzzerRandom.h`, and `<string>`. Callers must provide the full driver option state and command-line context.

## Integration Points
`FuzzerDriver.cpp` calls `FuzzWithFork` when `-fork=N` is set after normal initialization and before merge/loop modes. The implementation uses command, I/O, merge, SHA1, trace-PC, and utility helpers.

## Risks
The API exits the process from the implementation rather than returning to a reusable caller. Since fork mode reconstructs command lines from `Args`, changes to driver flag names or option semantics must be kept in sync.

## Test and Build Signals
Signals include successful compilation of driver-to-fork linkage, fork-mode progress logs, child process exits being handled correctly, and merged corpus files appearing in the main corpus.
