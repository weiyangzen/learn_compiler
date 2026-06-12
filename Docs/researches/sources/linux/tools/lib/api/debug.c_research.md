# Research: sources/linux/tools/lib/api/debug.c

## Purpose
This file implements libapi's configurable diagnostic print callbacks and the default stderr printer.

## Important APIs/Data Structures
- `static int __base_pr(const char *format, ...)` writes formatted output to `stderr` with `vfprintf()`.
- Global callbacks `__pr_warn` and `__pr_info` default to `__base_pr`; `__pr_debug` defaults to `NULL`.
- Public function `libapi_set_print()` replaces the warn/info/debug callbacks.

## Control Flow
1. Default warning and info output are available immediately through globals.
2. `libapi_set_print(warn, info, debug)` assigns the three global function pointers.
3. Internal macros in `debug-internal.h` consult those globals when emitting messages.

## Dependencies
- Standard `stdio.h` and `stdarg.h`.
- Public `debug.h` for callback type and function prototype.
- Internal `debug-internal.h` for global declarations.

## Integration Points
- Libapi users can redirect diagnostics to tool-specific UI/logging by calling `libapi_set_print()`.
- Libapi internal files use `pr_warn`, `pr_info`, and `pr_debug` rather than calling this file directly.

## Risks
- Global callback mutation is not thread-safe.
- Passing `NULL` disables that log level; intentional, but callers may silence warnings accidentally.
- No format attribute is attached to callback typedef or base function declaration, reducing compile-time format checking.

## Test/Build Signals
- Build signal: links with internal uses of `__pr_warn`, `__pr_info`, and `__pr_debug`.
- Runtime smoke test: call `libapi_set_print()` with a test callback and verify internal warnings route through it.
