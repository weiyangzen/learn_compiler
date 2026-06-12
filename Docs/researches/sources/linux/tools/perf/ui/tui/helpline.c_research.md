# Research: sources/linux/tools/perf/ui/tui/helpline.c

## Purpose
Implements helpline display for the SLang TUI backend.

## Important APIs/Data Structures
Defines `ui_helpline__last_msg`, `tui_helpline__set`, a TUI `struct ui_helpline`, and `ui_helpline__init`.

## Control Flow
Push writes the message to the last terminal row, stores it in `ui_helpline__current`, and refreshes. Formatted show buffers text until newline, marks that a helpline was set, and then replaces the displayed line under `ui__lock`.

## Dependencies
Depends on SLang screen APIs, generic helpline/UI state, Linux string helpers, and the global UI mutex.

## Integration Points
Installed by `ui__init` in TUI setup. Used by browsers, errors, warnings, and progress interactions that need status text.

## Risks
The static backlog must remain within `ui_helpline__last_msg`. If a formatted message has no newline, it stays buffered. Rendering assumes a valid SLang screen.

## Test/Build Signals
Runtime signal is visible bottom-line help text, correct replacement after warnings, and fatal-error prompt reuse of `ui_helpline__last_msg` on exit.
