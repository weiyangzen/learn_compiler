# Research: sources/linux/scripts/kconfig/gconf.c

## Purpose
`gconf.c` implements the GTK 3 graphical Kconfig front end. It renders the finalized menu tree, allows users to toggle tristate options and edit string/int/hex values, displays help text, supports single/split/full tree views, and loads/saves configurations through the core confdata API.

## Important APIs/Data Structures
- UI state includes `view_mode`, `opt_mode`, `show_name`, `show_range`, `show_value`, `browsed`, and `selected`.
- GTK objects include the main window, tree views, text view, paned containers, toolbar buttons, tree stores, text tags, and menu icon pixbuf.
- Tree model columns are enumerated as `COL_OPTION`, `COL_NAME`, `COL_NO`, `COL_MOD`, `COL_YES`, `COL_VALUE`, `COL_MENU`, `COL_COLOR`, edit/pixbuf/toggle columns, and `COL_NUMBER`.
- Key callbacks include load/save handlers, option-mode handlers, tree click/key/cursor handlers, and window close handlers.

## Control Flow
`main()` initializes GTK, locates `gconf.ui`, parses Kconfig, tags root menus, initializes widgets and tree models, reads `.config`, displays the full view, and enters `gtk_main()`. Tree construction flows through `display_tree()` and `_display_tree()`, with `set_node()` calculating a row's prompt, symbol value, available tristate states, editability, color, icon visibility, and radio/check state.

User events update symbols with `change_sym_value()`, `toggle_sym_value()`, or `renderer_edited()`, then refresh the tree stores. View switching through `set_view_mode()` rebuilds visible tree content. Load/save callbacks call `conf_read()`, `conf_write()`, and `conf_write_autoconf()`. Closing the window prompts to save when `conf_get_changed()` reports dirty state.

## Dependencies
The file depends on GTK/GDK/Pango, `lkc.h`, the generated UI file `scripts/kconfig/gconf.ui`, icon files under `scripts/kconfig/icons`, and core Kconfig APIs for parsing, menu traversal, symbol mutation, help rendering, and configuration persistence.

## Integration Points
It integrates Kconfig's `struct menu` tree with `GtkTreeStore` rows by storing raw `struct menu *` in `COL_MENU`. Dirty-state integration comes through `conf_set_changed_callback()`. Help text comes from `menu_get_ext_help()`. Build integration depends on `gconf-cfg.sh` discovering GTK flags.

## Risks
The UI keeps raw pointers into global Kconfig structures, so stores must be rebuilt after any operation that changes symbol state assumptions. Missing UI/icon assets degrade startup or toolbar rendering. The code assumes GTK main-thread access. Save-on-exit behavior depends on correct dirty-state updates from symbol and confdata paths.

## Test/Build Signals
Build signal is successful `make gconfig` with GTK 3 headers and libraries. Runtime smoke tests should parse a Kconfig file, switch all view modes, toggle boolean/tristate symbols, edit scalar symbols, load and save alternate configs, verify dirty save-button sensitivity, and confirm help text updates on selection.
