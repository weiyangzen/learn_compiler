# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerUtilDarwin.cpp

## Purpose
Provides Darwin-specific command execution, output discard, and thread naming stubs for libFuzzer.

## Important APIs and Data Structures
Implements `ExecuteCommand`, `DiscardOutput`, and `SetThreadName`. Static state guarded by `SignalMutex` tracks active concurrent command executions and saved signal masks/handlers.

## Control Flow
`ExecuteCommand` reimplements `system()` with `posix_spawn` to avoid Darwin libc's concurrency limitation. The first active thread ignores SIGINT/SIGQUIT and blocks SIGCHLD, each child resets signal defaults and masks, and the last active thread restores parent signal state.

## Dependencies
Compiled for `LIBFUZZER_APPLE`. Depends on `FuzzerCommand.h`, `FuzzerIO.h`, `spawn.h`, signal APIs, `waitpid`, and `environ`.

## Integration Points
Used by merge/fork workflows and any code path that launches subprocesses on Apple platforms. `DiscardOutput` supports quiet merge attempts.

## Risks
Signal restoration must run on every path, so comments warn against early returns after state changes. Shell path is hardcoded to `/bin/sh`. Thread naming is intentionally unimplemented.

## Test and Build Signals
Darwin builds and concurrent command-execution tests are most relevant. Signal-interrupt behavior during merge/fork commands should be checked.
