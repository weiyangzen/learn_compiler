# Research: sources/linux/tools/perf/ui/gtk/hists.c

## Purpose
Renders perf histograms and callchains in GTK tree views for the GTK report browser.

## Important APIs/Data Structures
Public APIs are `perf_gtk__init_hpp` and `evlist__gtk_browse_hists`. Important structures include GTK `GtkTreeStore`, `GtkTreeView`, `GtkTreeIter`, `struct perf_hpp`, `struct perf_hpp_fmt`, `struct hists`, `struct hist_entry`, and callchain nodes/lists.

## Control Flow
Initialization replaces selected HPP color callbacks with GTK markup emitters. `evlist__gtk_browse_hists` creates a main window and notebook, then adds one page per event or group leader. Non-hierarchy mode iterates hists entries, fills columns from HPP formats, and recursively appends callchains. Hierarchy mode builds merged sort-key columns and recursively adds hierarchy children, no-entry rows, and leaf callchains.

## Dependencies
Depends on GTK widgets, perf hists/HPP formatting, evsel groups, callchain formatting, sort/hierarchy state, symbol configuration, helpline, and GTK context setup.

## Integration Points
Provides the GTK equivalent of TUI/stdio hist rendering. It consumes shared `perf_hpp__format` definitions from `ui/hist.c` and is selected when `use_browser == 2`.

## Risks
Column count is capped at `MAX_COLUMNS`; complex dynamic/hierarchy formats can exceed assumptions. Symbol column detection is approximate. Markup strings must be valid Pango markup. Tree expansion behavior depends on row activation only, with less interactivity than TUI.

## Test/Build Signals
Build requires GTK and shared perf hist APIs. Runtime signals include GTK report window, per-event tabs, grouped-event handling, hierarchy view, callchain modes, min-percent filtering, and colored overhead columns.
