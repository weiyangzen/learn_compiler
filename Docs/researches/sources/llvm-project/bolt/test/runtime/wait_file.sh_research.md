# Research: sources/llvm-project/bolt/test/runtime/wait_file.sh

## Purpose
This shell helper waits until a file exists and is no longer open by another process, supporting tests that read asynchronously produced output.

## Important APIs/data structures
It defines `check_file` and `wait_file`. `check_file` uses `[ -f ]` and `fuser -s`; `wait_file` loops with a ten-second maximum.

## Control flow
The script reads the target path from `$1`, tests the file, sleeps while it is missing or open, and exits one on timeout or unexpected `fuser` failures.

## Dependencies
It depends on Bash, `sleep`, and `fuser`; the surrounding lit test declares the `fuser` feature.

## Integration points
It is used by instrumentation tests where child processes may keep the output file open after the parent returns.

## Risks
The ten-second timeout can be flaky under slow systems. `fuser` exit-code semantics are essential and platform-specific.

## Test/build signals
Success is a zero exit after the file becomes closed; timeout prints `The file does not exist or the test hung!`.
