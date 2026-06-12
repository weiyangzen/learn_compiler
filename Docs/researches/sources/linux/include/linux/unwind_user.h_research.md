# Research: sources/linux/include/linux/unwind_user.h

## Purpose
This header declares the architecture-assisted user stack unwinding API.

## Important APIs/Data Structures
It includes `struct unwind_stacktrace` from `unwind_user_types.h`, architecture hooks from `asm/unwind_user.h`, optional frame initialization macros, `unwind_user_at_function_start`, and `unwind_user`.

## Control Flow
Architecture headers may define frame initialization and function-start detection. If not, this header supplies harmless defaults. `unwind_user` is the external entry point for collecting up to a requested number of entries.

## Dependencies
It depends on generic unwind user types and architecture-specific unwind support.

## Integration Points
Deferred unwinding, tracing, profiling, and perf-like facilities use this interface to collect userspace instruction pointers.

## Risks
Architecture defaults may disable richer behavior silently. Callers must respect maximum entry counts and handle faults or unsupported unwind mechanisms.

## Test/Build Signals
Signals include architecture builds with and without frame-pointer support, user stack unwinding tests, and function-start detection checks.
