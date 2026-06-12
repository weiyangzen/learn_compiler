# Research: sources/linux/tools/perf/ui/tui/tui.h

## Purpose
Declares TUI-specific progress initialization.

## Important APIs/Data Structures
Exports `void tui_progress__init(void)`.

## Control Flow
TUI setup calls this after SLang/browser initialization to install the TUI progress backend.

## Dependencies
No direct includes; implementation depends on generic progress and SLang.

## Integration Points
Included by `tui/setup.c` and `tui/progress.c`.

## Risks
Small header, but the function is meaningful only in TUI-enabled builds.

## Test/Build Signals
Build signal is successful linking of `tui_progress__init`. Runtime signal is TUI progress bars replacing null progress ops.
