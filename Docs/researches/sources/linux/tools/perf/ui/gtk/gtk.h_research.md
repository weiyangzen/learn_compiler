# Research: sources/linux/tools/perf/ui/gtk/gtk.h

## Purpose
Declares the GTK UI backend interface and process-wide GTK context for perf.

## Important APIs/Data Structures
Defines `struct perf_gtk_context` with main window, notebook, optional info bar/message label, status bar, and status-bar context ID. Declares initialization, exit, context activation/deactivation, helpline/progress/HPP setup, histogram browsing, annotation, and common GTK helpers.

## Control Flow
GTK backend setup calls `perf_gtk__init`, activates a context around a main window, populates hist or annotation views, runs `gtk_main`, then deactivates and exits.

## Dependencies
Includes GTK while suppressing strict-prototype diagnostics. Forward-declares perf evsel/evlist/hist types to keep the header lightweight.

## Integration Points
Used by the dynamically loaded `libperf-gtk.so` backend and GTK source files. `setup.c` resolves `perf_gtk__init` and `perf_gtk__exit` by symbol name.

## Risks
Global `pgctx` means only one active context is expected. Inline active-context checks only validate a non-null main window, not every widget field.

## Test/Build Signals
Build requires GTK2 support and compatible compiler diagnostics. Runtime signal is successful GTK backend initialization, histogram browsing, annotation tabs, status messages, and progress UI.
