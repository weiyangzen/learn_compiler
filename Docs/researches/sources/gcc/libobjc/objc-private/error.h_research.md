# Research: sources/gcc/libobjc/objc-private/error.h

## Purpose
`objc-private/error.h` declares the runtime's unrecoverable-error helper and documents the intended threshold for using it. It is the private contract behind `error.c`.

## Important APIs/Data Structures
The header declares `_objc_abort(const char *fmt, ...)` with the `noreturn` attribute. It defines no data structures, but its comment specifies that the function is meant for truly unrecoverable conditions such as memory exhaustion or irreconcilable module-load failures.

## Control Flow
There is no direct control flow here; the semantic effect is in how callers treat the declaration. By advertising `noreturn`, it lets the compiler and readers assume that any path invoking `_objc_abort` terminates immediately.

## Dependencies
The header is self-contained except for its include guard and the compiler's understanding of the `__attribute__((noreturn))` syntax. Runtime users also commonly include `objc-private/common.h` alongside it.

## Integration Points
Listed sources such as `memory.c`, `encoding.c`, `init.c`, and `objc-foreach.c` include this header to share a consistent fatal-error API. It therefore standardizes crash behavior across multiple runtime subsystems.

## Risks
The documentation and the actual call sites can drift: several listed sources use `_objc_abort` for malformed metadata, not just allocator or loader failures. If that usage broadens, the runtime's recoverability profile becomes harsher than the comment promises.

## Test/Build Signals
Successful builds require every `_objc_abort` call site to see this declaration and link to `error.c`. Static analysis and compiler warnings should also respect the `noreturn` attribute, preventing misleading control-flow assumptions after fatal calls.
