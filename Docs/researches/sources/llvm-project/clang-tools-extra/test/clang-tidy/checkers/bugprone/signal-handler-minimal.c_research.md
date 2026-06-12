# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/signal-handler-minimal.c

## Purpose
This C test validates `bugprone-signal-handler` with the `minimal` asynchronous-safe function set.

## Important APIs and Data Structures
Important APIs are `signal`, `_exit`, `memcpy`, `abort`, `_Exit`, `quick_exit`, and `SIG_DFL` from local `signal.h`, `stdlib.h`, `string.h`, and `unistd.h` fixtures.

## Control Flow
Handlers registered with `signal(SIGINT, ...)` call functions under the minimal safety profile. `_exit` and `memcpy` are expected to warn in this mode, while `abort`, `_Exit`, `quick_exit`, and resetting the signal disposition are accepted.

## Dependencies
It depends on the check option `AsyncSafeFunctionSet: minimal` and C header fixtures.

## Integration Points
It integrates configurable async-safety profiles with handler registration detection.

## Risks
Risks include confusing the minimal and POSIX safe sets or failing to connect registered handler functions to their bodies.

## Test/Build Signals
Signals are warnings in `handler_bad1` and `handler_bad2` only, with `handler_good` accepted.
