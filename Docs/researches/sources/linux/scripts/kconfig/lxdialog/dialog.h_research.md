# Research: sources/linux/scripts/kconfig/lxdialog/dialog.h

## Purpose
`dialog.h` is the shared header for menuconfig's lightweight ncurses dialog library. It defines color/theme structures, item-list structures, key constants, size limits, globals, and prototypes for all lxdialog widgets.

## Important APIs/Data Structures
- `struct dialog_color` and `struct dialog_info` define theme attributes for screen, boxes, buttons, menus, tags, checks, and arrows.
- `struct subtitle_list` represents breadcrumb subtitles under the backtitle.
- `struct dialog_item` and `struct dialog_list` implement shared menu/checklist item storage.
- Constants define key values, maximum input lengths, and minimum widget/window sizes.
- Public widget APIs include `dialog_yesno()`, `dialog_msgbox()`, `dialog_textbox()`, `dialog_menu()`, `dialog_checklist()`, and `dialog_inputbox()`.

## Control Flow
The header itself is declarative. Dialog modules initialize curses with `init_dialog()`, build item lists through `item_make()` and related helpers, render one widget, then return numeric actions to `mconf.c`.

## Dependencies
It depends on ncurses, POSIX headers, ctype/string/stdlib/bool support, and platform fallbacks for ACS line-drawing characters.

## Integration Points
All files under `lxdialog/` include this header. `mconf.c` consumes the dialog API and globals such as `dialog_input_result`, `saved_x`, and `saved_y`.

## Risks
Global item and dialog state means widgets are not reentrant. `MAX_LEN` and `MAXITEMSTR` truncate long input or prompts. Terminal capability fallbacks keep drawing portable but may reduce visual fidelity.

## Test/Build Signals
Compilation against both `ncursesw` and fallback `ncurses` is important. Runtime tests should exercise each dialog type under color and mono themes, small terminals, resize events, long prompts, long input, and escape handling.
