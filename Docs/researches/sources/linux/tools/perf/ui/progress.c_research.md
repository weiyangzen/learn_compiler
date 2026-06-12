# Research: sources/linux/tools/perf/ui/progress.c

## Purpose
Implements backend-neutral progress tracking and dispatch for perf UI operations.

## Important APIs/Data Structures
Defines default null `ui_progress__ops`, global `ui_progress__ops`, and functions `ui_progress__update`, `__ui_progress__init`, and `ui_progress__finish`. `struct ui_progress` stores title, current/next/step/total counters, and size-display mode.

## Control Flow
Initialization sets counters and computes a default update step of total/16. Updates accumulate progress and call the backend only when crossing the next threshold. Finish dispatches to the backend finish callback if present.

## Dependencies
Depends on Linux kernel helper macros and `progress.h`.

## Integration Points
GTK and TUI backends replace `ui_progress__ops`. Generic perf loading/reporting code can use the same progress API regardless of UI mode.

## Risks
Progress is global-backend and single-operation oriented. If `total` is zero, step becomes one but backend update logic may still need to guard division. Large advances may skip visual intermediate states by design.

## Test/Build Signals
Build validates backend ops shape. Runtime signals are throttled progress updates in TUI/GTK and harmless no-op behavior when no UI backend is active.
