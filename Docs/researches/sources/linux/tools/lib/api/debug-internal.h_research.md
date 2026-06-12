# Research: sources/linux/tools/lib/api/debug-internal.h

## Purpose
This internal header provides libapi-local logging macros that prefix messages with `libapi:` and dispatch through configurable print callbacks.

## Important APIs/Data Structures
- Includes public `debug.h` for `libapi_print_fn_t`.
- Internal callback globals: `__pr_warn`, `__pr_info`, and `__pr_debug`.
- Macro `__pr(func, fmt, ...)` checks a callback pointer and invokes it.
- Convenience macros: `pr_warn`, `pr_info`, and `pr_debug`.

## Control Flow
- Each logging macro expands to a guarded callback invocation. If the callback pointer is `NULL`, no message is emitted.
- Formatting always injects a `libapi: ` prefix before the caller's format string.

## Dependencies
- Requires `debug.c` to define the callback globals.
- Depends on C variadic macro support.

## Integration Points
- Used by libapi implementation files that need diagnostics without exposing internal names.
- External tools can redirect output through `libapi_set_print()` from `debug.h`.

## Risks
- The header exposes `extern` internal globals, so accidental direct mutation is possible from any code including it.
- Callbacks are global and unsynchronized; concurrent reconfiguration can race with logging.
- Format checking depends on callback implementations; the typedef does not carry compiler format attributes.

## Test/Build Signals
- Compile signal is successful macro expansion in C files including this header.
- Runtime signal: warning/info messages go to stderr by default, while debug messages are silent unless configured.
