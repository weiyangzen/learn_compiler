# Research: sources/linux/scripts/kconfig/mconf.c

## Purpose
`mconf.c` implements the classic ncurses `menuconfig` front end. It renders Kconfig menus through lxdialog, supports toggling symbols, editing scalar values, entering choices, searching symbols, loading/saving configs, and prompting to save on exit.

## Important APIs/Data Structures
- UI state includes `current_menu`, `child_count`, `indent`, `single_menu_mode`, `show_all_options`, `save_and_exit`, and `silent`.
- `filename` tracks the active configuration file shown in the backtitle.
- Breadcrumbs are held as `subtitle_part` entries in `trail`, converted to lxdialog `subtitle_list`.
- Main interaction helpers include `build_conf()`, `conf()`, `conf_choice()`, `conf_string()`, `search_conf()`, `conf_load()`, `conf_save()`, and `handle_exit()`.

## Control Flow
`main()` parses optional silent mode, parses Kconfig, reads the current config, initializes curses, sets callbacks, and repeatedly enters `conf(&rootmenu, NULL)` until exit handling no longer returns `KEY_ESC`. `build_conf()` walks visible menu children and creates lxdialog items tagged as menus, toggles, scalars, comments, or separators. `conf()` displays the menu, decodes dialog return codes, and dispatches to submenu navigation, tristate mutation, string editing, search, save/load, help, and show-all toggling.

Search flow prompts for a substring/regex, strips `CONFIG_` if present, uses `sym_re_search()`, renders relation text from `get_relations_str()`, and uses numbered jump keys to re-enter the matching menu. Exit flow prompts to save dirty configs, writes `.config`, writes autoconf outputs, and restores the terminal.

## Dependencies
It depends on `lkc.h`, lxdialog APIs, `mnconf-common.h`, list helpers, locale/signal handling, and core confdata/menu/symbol APIs. Environment variable `MENUCONFIG_MODE` enables single-menu mode.

## Integration Points
The file bridges `struct menu` and `struct symbol` state into lxdialog items. It receives dirty-state and message callbacks from `confdata.c`. It uses `menu_get_ext_help()` and shared search-jump helpers from `mnconf-common.c`.

## Risks
Menu item tags and dialog return codes are tightly coupled with lxdialog implementation. Recursive menu navigation must keep subtitle trail entries balanced. Signal handling exits through `handle_exit()`, so cleanup and save prompts run during interrupt paths. Show-all mode and visibility checks affect which hidden or promptless nodes can be displayed.

## Test/Build Signals
Build signal is successful `make menuconfig` after `mconf-cfg.sh` discovers ncurses. Runtime checks should cover toggles, modules-disabled behavior, choices, scalar validation, search and jump keys, load/save alternate config, single-menu mode, show-all mode, small terminal handling, resize, and SIGINT exit.
