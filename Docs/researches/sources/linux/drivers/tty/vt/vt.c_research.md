# Research: sources/linux/drivers/tty/vt/vt.c

## Purpose

`vt.c` is the core Linux virtual terminal implementation. It manages virtual console allocation, screen memory, terminal escape-sequence parsing, Unicode-aware console writes, cursor and attributes, console switching, TTY driver operations, `/dev/ttyN` integration, console driver binding, screen blanking, palette/font operations, VT notifiers, and exported helpers used by selection and `/dev/vcs*`.

The file implements a VT102-like terminal with Linux-specific extensions and bridges three major interfaces: the TTY layer, low-level console drivers (`struct consw`), and VT/console userspace ioctls.

## Important APIs and Data Structures

- Global console state:
  - `struct vc vc_cons[MAX_NR_CONSOLES]`: exported array of virtual consoles.
  - `fg_console`, `last_console`, `want_console`: foreground and pending switch state.
  - `conswitchp`, `con_driver_map[]`, and `registered_con_driver[]`: low-level console driver selection and registration.
  - `console_driver`: TTY driver for `/dev/tty1..`.
- Notifiers:
  - `vt_notifier_list`
  - `register_vt_notifier()`, `unregister_vt_notifier()`
  - `notify_write()` and `notify_update()`
- Unicode screen shadow:
  - `vc_uni_lines`, managed by helpers such as `vc_uniscr_alloc()`, `vc_uniscr_check()`, `vc_uniscr_copy_line()`, and scroll/copy helpers.
- Terminal parser state:
  - `enum vc_ctl_state`
  - `vc->vc_state`, `vc->vc_par[]`, `vc->vc_npar`, and `vc->vc_priv`.
- Exported or cross-file functions include `vc_font_pitch()`, `vc_font_size()`, `schedule_console_callback()`, `update_region()`, `invert_screen()`, `redraw_screen()`, `vc_cons_allocated()`, `vc_allocate()`, `__vc_resize()`, `set_console()`, `vt_kmsg_redirect()`, `tioclinux()`, `vty_init()`, `con_is_bound()`, `con_is_visible()`, `do_take_over_console()`, `give_up_console()`, `do_blank_screen()`, `do_unblank_screen()`, `poke_blanked_console()`, `con_set_cmap()`, `con_get_cmap()`, `con_font_op()`, `screen_glyph()`, `screen_glyph_unicode()`, `screen_pos()`, `vcs_scr_readw()`, `vcs_scr_writew()`, and `vcs_scr_updated()`.

## Control Flow

Initialization happens in stages. `con_init()` is a `console_initcall` that starts the low-level console driver, initializes the initial VCs, sets up screen memory, clears or saves the initial screen, and optionally registers the VT console for printk. `vty_init()` later registers `/dev/tty0`, initializes `/dev/vcs*`, allocates and registers the TTY driver, initializes keyboard support, and initializes console maps. `vtconsole_class_init()` creates sysfs entries for console drivers.

TTY writes enter through `con_write()` or `con_put_char()`, both calling `do_con_write()`. `do_con_write()` takes `console_lock`, hides the cursor, translates bytes through `vc_translate()`, sends `VT_PREWRITE` notifications, handles control characters through `do_con_trol()`, or displays normal characters through `vc_con_write_normal()`. It batches visible output in a `vc_draw_region` and flushes through `con_putcs()` when needed.

UTF-8 handling is performed by `vc_translate_unicode()`, which accumulates continuation bytes, rejects overlong or invalid sequences, and returns replacement characters on bad input. `vc_process_ucs()` uses `ucs.c` helpers to decide whether Unicode input is double-width, zero-width, recomposable, or ignorable. `vc_get_glyph()` maps Unicode to console glyphs, tries fallback characters when the font lacks a glyph, and uses the Unicode shadow buffer when the displayed glyph no longer fully represents the original code point.

Escape-sequence handling is state-machine based. `handle_ascii()` processes control bytes, `handle_esc()` handles single ESC commands, `do_con_trol()` parses CSI/OSC/DCS-like states, `csi_ECMA()` handles standard CSI actions, `csi_DEC()` handles DEC private sequences, `csi_m()` handles SGR attributes and colors, and `csi_RSB()` handles Linux private `CSI ]` controls.

Console switching is asynchronous. `set_console()` records `want_console` and schedules `console_callback()`. The callback takes `console_lock`, performs pending switches via `change_console()`, pokes blanking, applies scrollback deltas, handles expired blank timers, and notifies updates.

Allocation and resizing are managed by `vc_allocate()`, `vc_do_resize()`, and `__vc_resize()`. These allocate or replace screen buffers, keep Unicode shadow buffers in sync, update tty window size when appropriate, and notify VT events.

## Dependencies

- TTY core: `struct tty_driver`, `tty_operations`, line discipline constraints, port install/cleanup, resize, flow control, and termios flags.
- Low-level console drivers: `struct consw` operations for startup, init, deinit, resize, scroll, putc/putcs, cursor, palette, font, blanking, and screen save/switch.
- Keyboard subsystem in `keyboard.c`: mode bits, LED state, reset, keyboard initialization, and keyboard-driven console switching/scrollback.
- Selection subsystem: `clear_selection()`, `vc_is_sel()`, and selection highlighting interactions.
- `/dev/vcs*` subsystem: exported screen and Unicode helpers are consumed by `vc_screen.c`.
- Unicode helpers from `ucs.c` and console map functions for translation and glyph mapping.
- Kernel workqueues, timers, notifier chains, cdev/device/sysfs, uaccess, memory allocation, and capability/ioctl infrastructure.

## Integration Points

- `selection.c` uses `invert_screen()`, `complement_pos()`, `screen_glyph()`, `screen_glyph_unicode()`, `mouse_report()`, and mouse-reporting state.
- `vc_screen.c` uses screen-position, screen read/write, Unicode-copy, and VT notifier APIs.
- `keyboard.c` calls `set_console()`, `scrollback()`, `scrollfront()`, `schedule_console_callback()`, and keyboard mode helpers are called by terminal escape handling.
- `vt_ioctl.c` is the broader ioctl dispatcher; Linux-specific `TIOCLINUX` handling is in `tioclinux()`.
- Low-level console drivers take over through `do_take_over_console()` and give up through `give_up_console()`.
- The printk console path uses `vt_console_print()` when `CONFIG_VT_CONSOLE` is enabled and may redirect messages through `vt_kmsg_redirect()`.

## Risks

- `vt.c` is highly stateful. Parser state, cursor state, keyboard mode bits, screen buffers, Unicode shadow buffers, and low-level driver state must remain synchronized.
- Locking is delicate. `console_lock` protects most VC state, but user copies, sysfs device destruction, console driver unregister, and printk paths require lock dropping or special handling.
- Unicode rendering is an approximation over legacy cell buffers. Double-width cells, zero-width marks, VS16, recomposition, fallback glyphs, and scrollback reverse translation can diverge from user expectations.
- Escape-sequence compatibility is broad and legacy-sensitive; changes can regress terminal applications, keyboard modes, mouse reporting, bracketed paste, or private Linux console controls.
- Resizing must preserve screen data, cursor bounds, unicode shadow lines, tty winsize, and low-level driver constraints without out-of-bounds copies.
- Console driver binding/unbinding involves module references, sysfs attributes, deferred destruction, and possible visible-console updates.
- Blanking and unblanking interact with timers, workqueues, graphics mode, low-level driver callbacks, oops handling, and power-management hooks.

## Test and Build Signals

- Build signal: `vt.o` compiles with selected VT, console, keyboard, and optional VT console configurations.
- TTY behavior signals include writing ASCII, UTF-8, invalid UTF-8, control characters, CSI/DEC sequences, SGR colors, private Linux sequences, alternate screen, mouse reporting, and bracketed paste.
- Console lifecycle signals include `/dev/ttyN` open/close, dynamic VC allocation, VT switching, resize, scrollback, blank/unblank, graphics/text mode transitions, and printk output redirection.
- Integration signals include working selection highlight/paste, `/dev/vcs*` reads and writes, keyboard LEDs and mode changes, sysfs `tty0/active`, `vtconsole` bind attributes, palette get/set, and font get/set/default operations.
- Unicode-specific tests should cover CJK wide characters, emoji width, variation selector 16, combining marks, recomposition, missing glyph fallback, and reads from `/dev/vcsu*`.
