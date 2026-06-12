# Research: sources/linux/tools/perf/ui/tui/util.c

## Purpose
Provides modal TUI utilities: popup menus, input windows, information/help/question windows, yes/no dialogs, and TUI error/warning handlers.

## Important APIs/Data Structures
Exports `ui__popup_menu`, `ui_browser__input_window`, `ui__info_window`, `ui__question_window`, `ui__help_window`, `ui__dialog_yesno`, and `perf_tui_eops`. Uses `struct ui_browser` with argv-backed menu entries.

## Control Flow
Popup menus show a browser and return selected index or key. Input windows draw a centered box, collect characters until enter/esc/timer, and copy into caller input. Info/question windows draw wrapped text and optionally wait for a key. Error/warning handlers format messages into question windows, falling back to stderr on allocation failure.

## Dependencies
Depends on SLang drawing, generic browser/keysyms/helpline/UI/util headers, tty defaults, and UI mutex.

## Integration Points
Used by script selection, map search, histogram context menus, help screens, warnings, and fatal prompts. Error ops are registered by TUI setup.

## Risks
Input buffer is static and capped at 50 bytes; overflow handling forces enter. Dialog dimensions derive from text width and terminal size, so long lines or small screens can render poorly. `ui__dialog_yesno` returns raw key rather than boolean semantics.

## Test/Build Signals
Runtime checks include popup selection, input entry/backspace, ESC cancellation, help windows, yes/no dialogs, and TUI warning/error display.
