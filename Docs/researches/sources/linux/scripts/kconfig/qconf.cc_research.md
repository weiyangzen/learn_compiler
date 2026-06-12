# Research: sources/linux/scripts/kconfig/qconf.cc

## Purpose
`qconf.cc` implements the Qt graphical Kconfig frontend used by `make xconfig`.

## Important APIs/Data Structures
Major classes are `ConfigSettings`, `ConfigItem`, `ConfigItemDelegate`, `ConfigList`, `ConfigInfoView`, `ConfigSearchWindow`, and `ConfigMainWindow`. They wrap Kconfig `struct menu`, `struct symbol`, and properties in Qt tree widgets, text browsers, dialogs, splitters, actions, and persistent settings. Important Kconfig calls include `conf_parse()`, `conf_read()`, `conf_write()`, `conf_write_autoconf()`, `sym_calc_value()`, `sym_toggle_tristate_value()`, `choice_set_value()`, `sym_re_search()`, and `menu_get_ext_help()`.

## Control Flow
`main()` parses Kconfig, marks root menus, creates `QApplication`, settings, and the main window. `ConfigMainWindow` builds actions, toolbars, menus, split views, help view, and search window wiring. `ConfigList::updateMenuList()` mirrors the current Kconfig subtree into `ConfigItem` objects. Keyboard/mouse/edit delegate handlers toggle symbols or update typed values, then refresh all lists. Close/save/load paths bridge to the common config writer.

## Dependencies
It depends on Qt Widgets, Kconfig backend headers, icon XPM assets under `scripts/kconfig/icons`, and settings storage under the `kernel.org/qconf` organization/app namespace.

## Integration Points
This is a frontend over the same parser and symbol evaluator as `conf`, `mconf`, and `nconf`. Search hyperlinks navigate back into visible menu entries through `sym_find()` and `sym_get_prompt_menu()`.

## Risks
UI state is synchronized through `menu->data` linked lists and `MENU_CHANGED` flags, so stale pointers or missed invalidation can desynchronize views. Search uses regular expressions from user input. Settings and splitter restoration must tolerate missing or old values.

## Test/Build Signals
`qconf-cfg.sh` and `make xconfig` validate Qt build integration. Kconfig unit tests indirectly validate the parser/symbol behavior this UI exposes; manual GUI smoke testing covers view modes, search, and save/load.
