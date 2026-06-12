# Research: sources/linux/include/linux/selection.h

## Purpose
This header declares the console selection, paste, mouse reporting, color table, and virtual-console screen access interfaces shared between console, tty, VT, vc_screen, and selection code.

## Important APIs/Data Structures
Public functions include `clear_selection()`, `set_selection_user()`, `set_selection_kernel()`, `paste_selection()`, `sel_loadlut()`, `mouse_reporting()`, `mouse_report()`, `vc_is_sel()`, `screen_pos()`, `screen_glyph()`, `screen_glyph_unicode()`, `complement_pos()`, `invert_screen()`, `getconsxy()`, `putconsxy()`, `vcs_scr_readw()`, `vcs_scr_writew()`, `vcs_scr_updated()`, `vc_uniscr_check()`, and `vc_uniscr_copy_line()`. It also declares `console_blanked` and default color arrays.

## Control Flow
TTY ioctl paths pass user or kernel selection requests into `set_selection_user()` or `set_selection_kernel()`. Paste operations call `paste_selection()`. Console rendering and vc_screen paths use screen-position and glyph helpers to read, write, invert, or update selected areas. Mouse event code uses `mouse_reporting()` and `mouse_report()`.

## Dependencies
The header includes `linux/tiocl.h` and `linux/vt_buffer.h`, and forward declares `struct tty_struct` and `struct vc_data`.

## Integration Points
It integrates virtual terminal selection state with TTY I/O, console rendering, mouse reporting, Unicode screen buffers, and vc_screen character device access.

## Risks
Several functions operate on console buffers and user pointers, so callers must respect locking, viewed-buffer state, and copy-from-user boundaries. Selection highlighting and screen updates must remain synchronized with console blanking and Unicode screen state.

## Test/Build Signals
Build signals include VT/console configurations that reference these declarations. Runtime signals include working text selection, paste, mouse reporting, vc_screen reads/writes, and correct highlight inversion under console redraws.
