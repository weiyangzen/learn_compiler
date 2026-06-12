# Research: sources/linux/scripts/kconfig/lxdialog/checklist.c

## Purpose
`checklist.c` implements the ncurses radio/check list dialog used by menuconfig choice selection. It displays selectable items, supports scrolling, and returns whether the user selected, requested help, resized, or escaped.

## Important APIs/Data Structures
- Public API: `dialog_checklist(const char *title, const char *prompt, int height, int width, int list_height)`.
- It consumes the global item list managed by `util.c` (`item_foreach()`, `item_set()`, `item_str()`, tags, data, selected state).
- Static layout state `list_width`, `check_x`, and `item_x` controls item rendering.
- Tags such as `X` and `:` distinguish selected options and non-selectable comments.

## Control Flow
The dialog finds the initial highlighted item from selected state or `X` tag, validates terminal size, creates a centered parent window and list subwindow, draws borders and buttons, then renders visible items. The input loop handles hotkeys, up/down and plus/minus scrolling, select/help buttons, resize, and escape. On select or help it marks the current item selected and returns button index.

## Dependencies
It depends on `dialog.h`, ncurses windows/key codes, shared color attributes in `dlg`, and item-list helpers from `util.c`.

## Integration Points
`mconf.c` uses this dialog in `conf_choice()` to display Kconfig choice members. The selected item's `data` pointer maps back to a `struct menu`, and the return code decides whether to set a choice value or show help.

## Risks
The code assumes item strings are present and shorter than the calculated width after truncation. Scrolling state and `choice` indexes must remain synchronized with `item_count()`. Resize handling destroys windows and restarts layout, so callers must tolerate `-ERRDISPLAYTOOSMALL`.

## Test/Build Signals
Build signal is successful `mconf` linking with lxdialog. Runtime checks should open a choice menu, move selection with arrows and hotkeys, request help, resize the terminal, and select a choice with more items than fit on screen.
