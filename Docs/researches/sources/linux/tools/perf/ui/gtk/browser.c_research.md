# Research: sources/linux/tools/perf/ui/gtk/browser.c

## Purpose
Contains common GTK browser utilities: signal handling, window sizing, percent-color markup, info bar setup, and status bar setup.

## Important APIs/Data Structures
Exports `perf_gtk__signal`, `perf_gtk__resize_window`, `perf_gtk__get_percent_color`, `perf_gtk__setup_info_bar`, and `perf_gtk__setup_statusbar`. Uses `struct perf_gtk_context` through global `pgctx`.

## Control Flow
Signal handler exits GTK UI and reports the signal. Resize queries the monitor geometry and sizes windows to three quarters of monitor dimensions. Info/status setup creates GTK widgets and stores handles in the active context.

## Dependencies
Depends on GTK/GDK APIs, perf color thresholds (`MIN_RED`, `MIN_GREEN`), and GTK context state declared in `gtk.h`.

## Integration Points
Called by GTK hists and annotate windows during setup. Percent color strings are consumed as Pango markup by GTK tree/list cell renderers.

## Risks
Uses GTK2-era APIs such as direct `window->window` access and `gdk_screen_get_monitor_geometry`. Context fields must be initialized before helpline/warning paths use them.

## Test/Build Signals
Build requires GTK headers and optional info-bar support macro. Runtime signals are correctly sized windows, status-bar messages, warning info bars where supported, and colorized high-overhead cells.
