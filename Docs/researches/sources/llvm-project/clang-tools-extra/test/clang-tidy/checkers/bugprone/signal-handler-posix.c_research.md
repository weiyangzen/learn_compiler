# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/signal-handler-posix.c

## Purpose
This C test validates `bugprone-signal-handler` with the broader POSIX asynchronous-safe function set.

## Important APIs and Data Structures
Important APIs are `signal`, `printf`, `abort`, `_Exit`, `_exit`, `quick_exit`, `memcpy`, and `SIG_DFL`.

## Control Flow
The bad handler calls `printf`, which should not be async-signal-safe. The good handler calls functions accepted by the POSIX profile, including `_exit` and `memcpy`, and is registered without diagnostics.

## Dependencies
It depends on local C headers and the option `AsyncSafeFunctionSet: POSIX`.

## Integration Points
It integrates POSIX safety tables with clang-tidy's signal-handler call graph analysis.

## Risks
Risks include stale async-safe function lists and mode-specific regressions where functions switch between minimal and POSIX behavior.

## Test/Build Signals
Signals are one warning for `printf` and no warnings for the POSIX-safe handler body.
