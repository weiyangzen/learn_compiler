# Research: sources/linux/scripts/kconfig/lxdialog/util.c

## Purpose
`util.c` provides shared ncurses dialog infrastructure for menuconfig: theme setup, screen initialization/cleanup, generic drawing, title/wrapping/button helpers, escape/resize handling, and the global item-list implementation.

## Important APIs/Data Structures
- Globals: `saved_x`, `saved_y`, `dlg`, `item_head`, `item_cur`, and `item_nil`.
- Theme functions configure `struct dialog_info` colors for mono, classic, black background, and blue-title themes.
- Public drawing/util APIs include `init_dialog()`, `end_dialog()`, `dialog_clear()`, `attr_clear()`, `print_title()`, `print_autowrap()`, `print_button()`, `draw_box()`, `draw_shadow()`, `first_alpha()`, `on_key_esc()`, and `on_key_resize()`.
- Item-list APIs include `item_reset()`, `item_make()`, `item_add_str()`, tag/data/selected setters, and iteration helpers.

## Control Flow
`init_dialog()` starts curses, checks minimum terminal size, stores the original cursor, applies the selected theme from `MENUCONFIG_COLOR`, enables keypad/cbreak/noecho, and clears the screen. Dialog widgets call drawing helpers to compose windows and use item-list helpers to render caller-provided rows. `on_key_esc()` temporarily disables keypad and reads pending bytes to distinguish real double escape from escape sequences. `item_reset()` frees the global list before callers rebuild menu rows.

## Dependencies
It depends on `dialog.h`, ncurses color/window APIs, variadic formatting, environment variable `MENUCONFIG_COLOR`, and standard string/ctype utilities.

## Integration Points
All lxdialog widgets use this file. `mconf.c` owns high-level item construction and dialog lifecycle, including signal cleanup through `saved_x`/`saved_y` and breadcrumb subtitles through `set_dialog_subtitles()`.

## Risks
The global item list is manual memory management and must be reset between menus. Theme initialization assumes terminal color support is accurately reported. Escape handling interacts with terminal timing and keypad mode. Text wrapping copies prompts into a fixed `MAX_LEN + 1` buffer and may truncate long prompts.

## Test/Build Signals
Runtime tests should cover all themes, terminal sizes below and above minimum, resize redrawing, subtitle overflow, escape and function-key handling, long prompts, long item lists, and repeated open/close cycles to catch item-list leaks.
