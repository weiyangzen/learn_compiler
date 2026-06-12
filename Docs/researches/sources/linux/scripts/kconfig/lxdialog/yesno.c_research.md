# Research: sources/linux/scripts/kconfig/lxdialog/yesno.c

## Purpose
`yesno.c` implements a two-button ncurses confirmation dialog used by menuconfig, primarily for save/discard prompts.

## Important APIs/Data Structures
- Public API: `dialog_yesno(const char *title, const char *prompt, int height, int width)`.
- Local state tracks selected button, current key, and window geometry.
- Button labels are rendered by shared `print_button()`.

## Control Flow
The function validates terminal size, centers and draws a dialog with title and wrapped prompt, renders Yes/No buttons, then loops on input. `y` returns `0`, `n` returns `1`, left/right/tab toggles button focus, space/enter returns the selected button index, escape delegates to `on_key_esc()`, and resize restarts layout.

## Dependencies
It depends on `dialog.h`, ncurses, shared drawing helpers, color attributes, and escape/resize helpers from `util.c`.

## Integration Points
`mconf.c` calls it from `handle_exit()` when unsaved configuration changes exist. The return convention maps directly to save, discard, or continue configuration behavior.

## Risks
The numeric return convention is caller-coupled. Small terminals return `-ERRDISPLAYTOOSMALL`, which callers must handle. Escape behavior intentionally requires the shared double-escape logic.

## Test/Build Signals
Runtime checks should confirm `y`, `n`, tab/arrow navigation, enter/space selection, escape, double escape, terminal resize, and too-small terminal behavior during menuconfig exit.
