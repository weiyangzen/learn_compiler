# Research: sources/linux/tools/perf/ui/util.c

## Purpose
Implements backend-neutral error and warning dispatch with stdio defaults.

## Important APIs/Data Structures
Defines default `perf_error_ops`, static current `perf_eops`, and exports `ui__error`, `ui__warning`, `perf_error__register`, and `perf_error__unregister`.

## Control Flow
Calls to `ui__error` and `ui__warning` dispatch to registered backend ops. Without a registered backend, errors/warnings print to stderr; warnings respect global `quiet`. Register succeeds only when default ops are active, and unregister succeeds only for the current ops pointer.

## Dependencies
Depends on stdio, varargs declarations from `util.h`, and perf debug global `quiet`.

## Integration Points
TUI and GTK setup register their backend error handlers. Other perf modules call generic `ui__error`/`ui__warning`.

## Risks
Only one backend may register at a time. Callers must pair unregister with the same ops pointer. Warning suppression via `quiet` occurs both in wrapper and default handler.

## Test/Build Signals
Runtime checks include stderr errors in stdio mode, TUI modal errors, GTK dialog errors, warning suppression under quiet, and register/unregister failure on mismatched nesting.
