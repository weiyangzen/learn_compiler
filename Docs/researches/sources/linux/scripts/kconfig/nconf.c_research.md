# Research: sources/linux/scripts/kconfig/nconf.c

## Purpose
`nconf.c` implements the ncurses-based `nconfig` Kconfig UI. It presents the parsed Kconfig menu tree, lets users navigate menus, toggle bool/tristate symbols, edit string/int/hex symbols, search symbols, and load/save alternate configuration files.

## Important APIs/Data Structures
Key state is held in `struct mitem`, `curses_menu_items`, `k_menu_items`, `current_menu`, `show_all_items`, and `single_menu_mode`. Important entry points are `main()`, `conf()`, `selected_conf()`, `conf_choice()`, `conf_string()`, `conf_load()`, `conf_save()`, and `search_conf()`. It depends heavily on Kconfig APIs such as `conf_parse()`, `conf_read()`, `conf_write()`, `conf_write_autoconf()`, `menu_is_visible()`, `sym_toggle_tristate_value()`, `sym_set_tristate_value()`, `sym_set_string_value()`, `choice_set_value()`, and `sym_re_search()`.

## Control Flow
`main()` parses the Kconfig file, reads the current config, initializes curses, creates the curses `MENU`, and loops through `conf(&rootmenu)` until exit. `build_conf()` recursively converts visible menu nodes into curses items. `selected_conf()` displays the current menu, handles navigation/search/function keys, then dispatches actions by item tag: submenu, tristate, choice, or string. Choice and string editing use separate modal loops.

## Dependencies
The file includes ncurses menu/panel/form headers, `lkc.h`, `mnconf-common.h`, and `nconf.h`. It requires a parsed `rootmenu` and Kconfig symbol/menu model.

## Integration Points
It is the terminal UI frontend for the common Kconfig backend. Dialog and scroll-window rendering is delegated to `nconf.gui.c`, while search result formatting comes from `mnconf-common.h` helpers.

## Risks
The UI uses fixed-size arrays and 256-byte item strings, so very large menus or prompts may truncate. Terminal size, function-key availability, and ESC timing affect interaction. Incorrect changed-state propagation in symbol APIs would leave stale values on screen.

## Test/Build Signals
Build coverage comes from `make nconfig` and ncurses availability. Behavioral confidence comes from Kconfig tests exercising choices, string validation, dependency visibility, recursive dependency errors, and config read/write paths used by this UI.
