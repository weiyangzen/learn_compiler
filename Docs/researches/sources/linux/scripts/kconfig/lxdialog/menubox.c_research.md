# Research: sources/linux/scripts/kconfig/lxdialog/menubox.c

## Purpose
`menubox.c` implements the main scrolling ncurses menu dialog used by `menuconfig`. It displays a list of Kconfig menu entries, supports hotkeys, paging, scroll persistence, and action buttons for select, exit, help, save, and load.

## Important APIs/Data Structures
- Public API: `dialog_menu(const char *title, const char *prompt, const void *selected, int *s_scroll)`.
- Static layout state `menu_width` and `item_x` controls item truncation and alignment.
- Shared item-list data stores each visible row string, tag, selected bit, and caller data pointer.
- Return codes encode actions: select/exit/help/save/load and direct keyboard operations such as yes/no/module/toggle/search/show-all.

## Control Flow
The dialog calculates size from the terminal, creates parent and subwindows, restores scroll from `*s_scroll` when valid, centers the selected item if needed, renders visible items and arrows, then enters an input loop. The loop resolves alphabetic hotkeys, movement, page up/down, button cycling, direct action keys, escape, and resize. Before returning an action, it stores the scroll position and marks the highlighted item selected.

## Dependencies
It depends on `dialog.h`, ncurses input/drawing, item-list helpers, `first_alpha()` for hotkey selection, and shared color/theme state.

## Integration Points
`mconf.c` builds rows in `build_conf()` and calls `dialog_menu()` from `conf()`. Item tags tell `mconf.c` whether a row is a menu, tristate, scalar, or separator/comment; item data maps back to `struct menu`.

## Risks
Return-code meanings are positional and coupled to `mconf.c`. Hotkey detection skips `YyNnMmHh` to reserve direct actions. Scroll restoration must be validated against changing item counts after configuration state changes. Long row strings are truncated to the calculated menu width.

## Test/Build Signals
Runtime signals include navigating large menus, using page keys, hotkeys, direct `y/n/m/space` actions, search `/`, show-all `z`, save/load buttons, terminal resize, and restoring scroll when returning to a menu.
