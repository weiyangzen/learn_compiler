# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerCommand.h

## Purpose
`FuzzerCommand.h` defines a small value-like interface for constructing subprocess command lines inside libFuzzer. It centralizes mutable argument handling, flag insertion/removal, and stdout/stderr redirection metadata.

## Important APIs and Data Structures
The main class is `fuzzer::Command`. It stores `Args`, `CombinedOutAndErr`, and `OutputFile`. Important methods include `addArgument`, `addArguments`, `removeArgument`, `hasArgument`, `hasFlag`, `getFlagValue`, `addFlag`, `removeFlag`, `setOutputFile`, `combineOutAndErr`, and `toString`. The static sentinel is `ignoreRemainingArgs()`, returning `-ignore_remaining_args=1`.

## Control Flow
Argument operations use `endMutableArgs()` to operate only before the ignore-remaining sentinel. Formatting in `toString()` concatenates all arguments, then appends output redirection and optional `2>&1` notation. Copy construction/assignment copy arguments and redirection state; move operations are explicitly deleted.

## Dependencies
It depends on `FuzzerDefs.h`, `FuzzerIO.h`, and standard `<algorithm>`, `<sstream>`, `<string>`, `<vector>`, and `<thread>`. Execution itself is external, handled by utility functions that consume `Command`.

## Integration Points
`FuzzerDriver.cpp`, `FuzzerFork.cpp`, and `FuzzerDataFlowTrace.cpp` use `Command` to run worker jobs, crash minimization subprocesses, merge steps, and data-flow collection binaries while preserving immutable target arguments after `-ignore_remaining_args=1`.

## Risks
`toString()` is diagnostic-oriented and does not shell-quote arguments, so it should not be treated as a safe shell command serialization for arbitrary paths or arguments. Flag matching is string-prefix based on `-flag=`, which matches libFuzzer's strict flag format but not alternate CLI syntaxes.

## Test and Build Signals
Signals include subprocess runs receiving the intended flags, flags after `-ignore_remaining_args=1` remaining untouched, worker logs redirected to expected files, and unit tests around add/remove/has flag behavior if command handling is changed.
