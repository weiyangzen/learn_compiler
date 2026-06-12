# Research: sources/linux/tools/objtool/signal.c

## Purpose
Installs alternate-stack signal handling for objtool so crashes, especially stack overflows, produce clearer diagnostics.

## Important APIs/Data Structures
- Static `stack_limit` stores the computed lower stack boundary.
- `is_stack_overflow()` checks whether a fault address is in the guard page below the stack limit.
- `signal_handler()` prints stack-overflow or crash messages and re-raises the signal for core dump behavior.
- `read_stack_limit()` reads `RLIMIT_STACK` and `/proc/self/maps`.
- `init_signal_handler()` sets up `sigaltstack()` and handlers for SIGSEGV, SIGBUS, SIGILL, and SIGABRT.

## Control Flow
Initialization computes the stack limit, allocates an alternate signal stack, registers handlers, and returns status. On signal, the handler writes a minimal async path message, restores default handling, and raises the signal again.

## Dependencies
Uses POSIX signal/resource APIs, `/proc/self/maps`, and objtool warning diagnostics.

## Integration Points
Called at objtool startup by `main()` before command dispatch.

## Risks
The stack-overflow heuristic assumes Linux `/proc/self/maps` format and a guard page immediately below the limit. The handler uses `snprintf()` before `write()`, which is pragmatic but not fully async-signal-safe.

## Test/Build Signals
Startup failure reports `getrlimit`, `fopen`, `sigaltstack`, or `sigaction` errors. Forced crashes should print `objtool crash` or `objtool stack overflow` before the default signal behavior.
