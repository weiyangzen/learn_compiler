# Research: sources/linux/tools/perf/ui/progress.h

## Purpose
Declares the generic progress API and backend operations for perf UI.

## Important APIs/Data Structures
Defines `struct ui_progress` and `struct ui_progress_ops`. Declares `ui_progress__init`, `ui_progress__init_size`, `ui_progress__update`, `ui_progress__finish`, `__ui_progress__init`, and global `ui_progress__ops`.

## Control Flow
Callers allocate a `struct ui_progress`, initialize it with a total and title, repeatedly update by an advance value, then finish.

## Dependencies
Includes Linux integer types; users also rely on `bool` being available through surrounding includes/configuration.

## Integration Points
Used by generic perf operations and implemented by TUI/GTK backends.

## Risks
The structure does not own `title`; callers must keep it valid for the progress lifetime. Backend callbacks are global and must be set before use.

## Test/Build Signals
Build signal is consistent API use across generic, TUI, and GTK sources. Runtime signal is correct progress display or no-op fallback depending on selected browser.
