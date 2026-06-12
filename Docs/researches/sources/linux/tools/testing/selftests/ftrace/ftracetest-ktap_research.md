# Research: sources/linux/tools/testing/selftests/ftrace/ftracetest-ktap

## Purpose
Small wrapper that runs `ftracetest` in KTAP mode for integration with the kselftest runner.

## Important APIs/Data Structures
Executes `./ftracetest -K -v` under `#!/bin/sh -e`.

## Control Flow
Immediately delegates to the main ftrace harness and propagates its exit status.

## Dependencies
Requires executable `ftracetest` in the current directory and all of its runtime prerequisites.

## Integration Points
Listed as `TEST_PROGS`, making it the default kselftest-facing ftrace entry point.

## Risks
Assumes current working directory contains `ftracetest`; relocation without install support can break execution.

## Test/Build Signals
Produces KTAP stream from `ftracetest`; any failure from the delegate exits the wrapper due to `-e`.
