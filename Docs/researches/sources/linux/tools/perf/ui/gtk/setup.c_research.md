# Research: sources/linux/tools/perf/ui/gtk/setup.c

## Purpose
Initializes and exits the GTK perf UI backend.

## Important APIs/Data Structures
Exports `perf_gtk__init` and `perf_gtk__exit`. Uses external `perf_gtk_eops`, generic error registration, GTK helpline/progress/HPP setup, and `pgctx`.

## Control Flow
Initialization registers GTK error handlers, installs helpline/progress/HPP callbacks, and calls `gtk_init_check`. Exit unregisters errors and quits the GTK main loop if a context is active.

## Dependencies
Depends on GTK backend headers, generic UI util error registration, and GTK availability at runtime.

## Integration Points
Loaded dynamically from `ui/setup.c` through `libperf-gtk.so`; symbol names are part of that dynamic contract.

## Risks
Initialization registers error handlers before `gtk_init_check` succeeds; failed initialization paths rely on caller cleanup. Exit is a no-op without active context, which may leave registered handlers if no context was activated.

## Test/Build Signals
Build requires GTK support. Runtime signal is that `setup_browser` can switch to GTK mode when requested and fall back cleanly when GTK initialization fails.
