# Research: sources/linux/drivers/auxdisplay/charlcd.c

## Purpose
Provides the character-LCD core used by multiple hardware drivers. It translates writes to `/dev/lcd` and in-kernel string output into a normalized set of `charlcd_ops`, manages cursor state and escape-sequence parsing, and adds optional timed backlight behavior plus reboot/shutdown notifier messaging.

## Important APIs/data structures
- `struct charlcd_priv`: wraps `struct charlcd` with backlight delayed work, flags, escape-sequence parser state, and driver-private storage.
- Public helpers `charlcd_alloc()`, `charlcd_free()`, `charlcd_register()`, `charlcd_unregister()`, `charlcd_backlight()`, and `charlcd_poke()`.
- `charlcd_write_char()` and `handle_lcd_special_code()` implement terminal-like semantics and the driver-specific `ESC [ L ...` control language.
- Global `the_charlcd` plus `charlcd_dev` expose a single miscdevice `/dev/lcd`.

## Control flow
- `charlcd_register()` calls `charlcd_init()`, which initializes state, invokes the hardware `init_display` op, writes a boot banner, sets `must_clear`, and then registers the miscdevice and reboot notifier.
- Writes to `/dev/lcd` go through `charlcd_write()`, which copies characters from userspace and feeds them to `charlcd_write_char()`.
- `charlcd_write_char()` handles raw characters, control characters (`\b`, `\f`, `\n`, `\r`, `\t`), ANSI-like clear/home sequences, and custom LCD extensions for display mode, cursor, blink, backlight, shifting, reinit, custom glyphs, and `gotoxy`.
- `charlcd_unregister()` removes the notifier/device, prints an unload message, cancels delayed backlight work, and turns off the backlight if supported.

## Dependencies
- Depends on hardware-specific `struct charlcd_ops` implementations provided by drivers such as `hd44780.c` and `lcd2s.c`.
- Uses miscdevice, reboot notifier, delayed work, atomic single-open control, and userspace copy helpers.
- References `CONFIG_PANEL_BOOT_MESSAGE`, `CONFIG_CHARLCD_BL_ON`, and `CONFIG_CHARLCD_BL_FLASH` for initial output behavior.

## Integration points
- Core abstraction consumed by HD44780-family, panel-parport, and LCD2S drivers.
- Exposes a write-only userspace API via `/dev/lcd`.
- Reboot notifier integration means the driver becomes part of system lifecycle messaging, not just I/O.

## Risks
- Uses a global singleton `the_charlcd`, so only one registered LCD is supported at a time.
- Escape-sequence handling is permissive and stateful; malformed sequences are mostly dropped once length limits are hit, which avoids crashes but can obscure user mistakes.
- Cursor bookkeeping is split between core state and hardware behavior, so buggy `charlcd_ops` can desynchronize logical and physical cursor position.
- Backlight tempo mode uses delayed work and locking; hardware drivers that sleep incorrectly or violate op assumptions can create racey user-visible behavior.

## Test/build signals
- `WARN_ON(!lcd->ops->init_display)` catches incomplete hardware implementations at registration time.
- Miscdevice registration and the presence of `/dev/lcd` are the main runtime success signal.
- Reboot notifier messages provide a visible integration signal on shutdown, halt, and poweroff.
