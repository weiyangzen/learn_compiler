# Research: sources/linux/tools/perf/ui/util.h

## Purpose
Declares generic UI utility functions and error-handler registration.

## Important APIs/Data Structures
Declares input/menu/help/dialog/info APIs, `struct perf_error_ops`, and `perf_error__register`/`perf_error__unregister`.

## Control Flow
Backend implementations provide menu/dialog/input behavior, while generic code calls these declarations. Error ops are installed during backend initialization and removed on exit.

## Dependencies
Includes stdarg for error/warning callbacks.

## Integration Points
Shared by TUI, GTK, scripts, browsers, and generic util error dispatch.

## Risks
Some declared UI functions are only meaningful in TUI builds; noninteractive callers must ensure the active backend supports them. Error ops receive `va_list` and must consume it carefully.

## Test/Build Signals
Build signal is all backend implementations matching the prototypes. Runtime signal is correct dispatch of popup, help, question, and error/warning UI functions.
