# Research: sources/linux/tools/perf/ui/gtk/progress.c

## Purpose
Implements the generic progress interface for the GTK backend using a small GTK window and progress bar.

## Important APIs/Data Structures
Exports `gtk_ui_progress__init`, which installs `gtk_ui_progress__ops`. Static `dialog` and `progress` keep the current GTK progress window and bar.

## Control Flow
On first update, the code creates a top-level window with a label and `GtkProgressBar`. Each update sets fraction and text, then manually drains pending GTK events because the main loop may not be running yet. Finish destroys the dialog and resets state.

## Dependencies
Depends on GTK and generic `ui_progress` structures.

## Integration Points
Registered during `perf_gtk__init`, so generic `ui_progress__update` calls use GTK while loading/reporting.

## Risks
`gtk_ui_progress__finish` assumes `dialog` is valid; calling finish before update may be unsafe depending on GTK behavior. Static state supports only one progress operation at a time.

## Test/Build Signals
Build requires GTK. Runtime signal is a visible progress window during long GTK-backed operations and proper disappearance after `ui_progress__finish`.
