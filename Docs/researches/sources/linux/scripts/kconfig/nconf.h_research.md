# Research: sources/linux/scripts/kconfig/nconf.h

## Purpose
`nconf.h` is the shared interface between the ncurses Kconfig UI controller and its drawing/dialog helpers.

## Important APIs/Data Structures
It defines external color attribute variables, the `function_key` enum for F1 through F9 actions, `extra_key_cb_fn` for scroll-window key callbacks, and prototypes for all dialog/rendering helpers implemented in `nconf.gui.c`. It also defines `max()` and `min()` statement-expression macros used by the UI code.

## Control Flow
The header has no runtime control flow. It enables `nconf.c` to initialize colors, draw menus/dialogs, request input, and show scrollable text without knowing the implementation details of the ncurses helper layer.

## Dependencies
It includes libc headers, ncurses headers, menu/panel/form support, and system headers used by the implementation files. Any source including it becomes tied to ncurses APIs and GNU C extensions used by the `max`/`min` macros.

## Integration Points
`nconf.c` uses the enum values to map function keys to handlers, while `nconf.gui.c` provides the declared functions and global attributes.

## Risks
Because many attributes are global externs, initialization order matters: `set_colors()` must run before rendering. The macro definitions evaluate operands once but rely on `typeof`, so portability is limited to compilers supporting GNU extensions.

## Test/Build Signals
Successful `nconfig` compilation verifies the declarations match implementation. Runtime tests are indirect through all ncurses UI operations.
