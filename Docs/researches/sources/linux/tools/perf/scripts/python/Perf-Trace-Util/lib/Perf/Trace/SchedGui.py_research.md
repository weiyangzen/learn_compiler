# Research: sources/linux/tools/perf/scripts/python/Perf-Trace-Util/lib/Perf/Trace/SchedGui.py

## Purpose

`SchedGui.py` provides wxPython drawing support for scheduler trace visualizations.

## Important APIs/Data Structures

`RootFrame` is the main UI class. It defines constants for layout dimensions and event marking width, stores a scheduler tracer object, manages a scrolled drawing panel, and tracks zoom and virtual dimensions.

## Control Flow

Construction creates the frame, scrolled window, drawing panel, event bindings, and initial geometry. Paint handlers compute the visible time range, ask the tracer to fill that zone, and draw rectangles. Mouse clicks map y coordinates to scheduler rows and call the tracer. Keyboard handlers zoom or scroll.

## Dependencies

It depends on `wx` from wxPython and a scheduler tracer object with methods such as `set_root_win()`, `interval()`, `nr_rectangles()`, `fill_zone()`, and `mouse_down()`.

## Integration Points

Scheduler analysis scripts can instantiate `RootFrame` to render trace intervals and update summary text through the GUI callbacks.

## Risks

wxPython is optional and import failure aborts the module. Some APIs such as `GetPositionTuple()` are version-sensitive. Time-to-pixel conversion uses floating values passed into wx drawing routines.

## Test/Build Signals

Import with wxPython installed and run a scheduler GUI script that supplies the expected tracer interface; visible rectangles, zooming, scrolling, and click summaries validate integration.
