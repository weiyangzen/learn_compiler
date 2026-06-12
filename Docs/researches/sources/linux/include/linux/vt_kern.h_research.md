# Research: sources/linux/include/linux/vt_kern.h

## Purpose
This header declares internal virtual terminal and console interfaces used by console, keyboard, translation, notifier, and VT switching code.

## Important APIs/data structures
- Console lifecycle APIs include `vc_allocate()`, `vc_cons_allocated()`, `vc_deallocate()`, `__vc_resize()`, and `vc_resize()`.
- Display operations include blank/unblank, palette reset, font operations, colormap get/set, scrollback/front, update/redraw/switch screen, and clearing attributes.
- Translation APIs under `CONFIG_CONSOLE_TRANSLATIONS` manage legacy/new translation tables and Unicode maps; otherwise stubs return success or `-EINVAL`.
- VT state includes `fg_console`, `last_console`, `want_console`, `vt_dont_switch`, `default_utf8`, and `global_cursor_default`.
- `struct vt_spawn_console` tracks a pid/signal pair protected by a spinlock.
- Notifier support uses `struct vt_notifier_param`, `register_vt_notifier()`, and `unregister_vt_notifier()`.
- Keyboard ioctl helpers cover keycodes, keymaps, LEDs, modes, Unicode reset, shift state, and console start/stop.

## Control flow
VT ioctl and console code allocate or resize `vc_data`, update buffers, redraw or switch screens, and emit VT events/notifier callbacks. Keyboard ioctls route through the declared `vt_do_*` helpers. Translation operations are compiled in only when console translations are enabled; otherwise callers receive stub behavior.

## Dependencies
The header depends on VT, KD, TTY, mutex, console structure, MM, console map, and notifier headers. It forward-references `struct consw`, `struct file_operations`, and user pointers for ioctl paths.

## Integration points
Core console code, `vt.c`, keyboard drivers, TTY ioctl handling, accessibility notifiers, boot cursor handling, and console translation maps all rely on these declarations.

## Risks
Many functions operate on global console state, so locking and foreground-console assumptions matter. Stubbed translation functions can hide missing feature support until runtime. User-pointer APIs require correct access validation in implementations. VT switching flags can affect user-visible console behavior.

## Test/build signals
Build with and without `CONFIG_CONSOLE_TRANSLATIONS`. Runtime signals include VT switching, resizing, font/colormap ioctls, keyboard mode/LED ioctls, notifier callbacks on character events, and boot cursor hide/show behavior.
