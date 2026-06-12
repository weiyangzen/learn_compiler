# Research: sources/linux/tools/perf/ui/tui/progress.c

## Purpose
Implements progress display for the SLang TUI backend.

## Important APIs/Data Structures
Exports `tui_progress__init`, which installs TUI progress ops. Uses `struct ui_progress`, SLang screen dimensions, and color set `HE_COLORSET_SELECTED`.

## Control Flow
Init adjusts progress step to screen width. Update refreshes dimensions, draws a centered box with title and a horizontal fill bar proportional to current/total, and uses unit formatting when `size` mode is enabled. Finish clears the box.

## Dependencies
Depends on generic progress/UI/browser headers, SLang, units formatting, and UI mutex locking.

## Integration Points
Registered during TUI initialization. Generic perf progress calls then render over the active terminal screen.

## Risks
No display occurs when `use_browser <= 0` or total is zero. Screen dimensions influence step and drawing; tiny terminals may produce poor layout. Static global backend supports one progress display at a time.

## Test/Build Signals
Runtime signals are visible progress bars during long TUI operations, size-formatted titles for byte counts, and clean clearing after finish.
