# Research: sources/linux/tools/perf/ui/helpline.c

## Purpose
Implements the backend-neutral helpline facade used by TUI, GTK, and default stdio behavior.

## Important APIs/Data Structures
Defines `ui_helpline__current`, default no-op `struct ui_helpline`, global `helpline_fns`, and wrappers such as `ui_helpline__push`, `ui_helpline__pop`, `ui_helpline__puts`, `ui_helpline__printf`, and `ui_helpline__vshow`.

## Control Flow
Before a backend registers operations, helpline calls are no-ops except formatted allocation failure fallback to stderr. Backends replace `helpline_fns`; wrappers then dispatch to backend push/pop/show implementations.

## Dependencies
Depends on stdio/stdlib/string, `helpline.h`, and `ui.h` for backend coordination.

## Integration Points
TUI and GTK setup install their own operations. Histogram browsers, warning paths, and UI dialogs use this facade without knowing the active backend.

## Risks
`ui_helpline__vpush` calls `vfprintf` after a failed `vasprintf` using the same `va_list`, which is generally unsafe after consumption. Global state is not inherently thread-safe; TUI show adds locking in its backend.

## Test/Build Signals
Build signal is all UI backends linking against the facade. Runtime signal is help/status text appearing in TUI/GTK and harmless no-op behavior in stdio mode.
