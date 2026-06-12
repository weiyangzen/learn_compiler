# Research: sources/llvm-project/bolt/test/runtime/X86/instrumentation-indirect.c

## Purpose
This C runtime test verifies BOLT instrumentation of indirect calls in a process that forks and handles signals.

## Important APIs and Data Structures
Important APIs are `foo`, `bar`, `sigHandler`, and `main`, plus POSIX `signal`, `fork`, `kill`, `usleep`, and `waitpid`.

## Control Flow
The parent repeatedly sends `SIGUSR1` while the child loops through indirect calls. The test runs both conservative and normal instrumentation with `--instrumentation-wait-forks=1`, then consumes the fdata and checks runtime output.

## Dependencies
It depends on Linux process/signal APIs, BOLT runtime instrumentation, PIE compilation, and lit per-test timeout support.

## Integration Points
It integrates instrumentation with fork synchronization, signal-handler execution, and indirect-call profiling under concurrency.

## Risks
Signals and fork timing can be flaky on slow systems, hence the timeout feature requirement. Instrumentation must be async-signal-tolerant enough for this test's handler path.

## Test/Build Signals
Signals are both instrumented variants printing `[child]` and `[parent]`, and the BOLTed binary preserving the same output.
