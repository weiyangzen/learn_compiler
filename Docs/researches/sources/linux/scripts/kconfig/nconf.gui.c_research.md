# Research: sources/linux/scripts/kconfig/nconf.gui.c

## Purpose
`nconf.gui.c` provides the reusable ncurses drawing primitives for `nconf.c`: color setup, centered text, simple dialogs, input boxes, refresh ordering, and scrollable text windows.

## Important APIs/Data Structures
Global attribute variables such as `attr_main_menu_fore`, `attr_dialog_box`, and `attr_input_field` are initialized by `set_colors()`. `struct nconf_attr_param` maps attributes to color pairs or non-color highlights. Public helpers include `print_in_middle()`, `get_line_no()`, `get_line()`, `get_line_length()`, `fill_window()`, `btn_dialog()`, `dialog_inputbox()`, `refresh_all_windows()`, `show_scroll_win()`, and `show_scroll_win_ext()`.

## Control Flow
`set_colors()` selects color or no-color theme tables, initializes curses color pairs, and stores final attributes. Dialog helpers compute required dimensions from text, create windows/subwindows or panels, post menus/forms, process key loops, and clean up curses resources. The scroll window creates a pad from the text and moves the viewport according to page and arrow keys.

## Dependencies
It depends on ncurses window, menu, panel, and form facilities through `nconf.h`; memory growth uses `xrealloc()` from Kconfig helpers.

## Integration Points
`nconf.c` calls these helpers for help text, search results, load/save prompts, invalid entry messages, and global refresh after menu changes.

## Risks
Window geometry is manually calculated and can become tight on small terminals. Input handling stores key codes as chars for printable input, which is suitable for the existing ASCII-oriented UI but fragile for complex multibyte editing. Resource cleanup must stay balanced for curses panels and menus.

## Test/Build Signals
Compile/link of `nconfig` validates the curses dependencies. Runtime signals are successful rendering of help/search dialogs, editable config values, and resize-safe refreshes during manual `make nconfig`.
