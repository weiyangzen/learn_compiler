# Research: sources/linux/drivers/accessibility/braille/braille_console.c

## Purpose
This file implements a minimal serial braille console path for VisioBraille-like hardware. It can mirror console output to a 40-cell braille display and, via the Insert key, switch into a browse mode that shows a window onto the active virtual console.

## Important APIs/Data Structures
- Module parameter `sound` and helper `beep()` control optional audible feedback through `kd_mksound`.
- Global state includes `console_buf[WIDTH]`, `console_cursor`, viewport coordinates `vc_x`/`vc_y`, and mode flags such as `console_show` and `console_newline`.
- `braille_write(u16 *buf)` formats a device-specific serial packet and sends it through `braille_co->write`.
- Notifier callbacks:
  - `keyboard_notifier_call()` handles mode switching and viewport navigation.
  - `vt_notifier_call()` tracks console writes and VT updates.
- Exported registration hooks:
  - `braille_register_console(struct console *console, int index, char *console_options, char *braille_options)`
  - `braille_unregister_console(struct console *console)`

## Control Flow
- Boot/runtime setup enters through `braille_register_console()`, which configures the underlying console, marks it enabled, stores it in `braille_co`, and registers keyboard and VT notifiers.
- In normal mode (`console_show=1`), `VT_WRITE` events update the one-line `console_buf`; each visible character either advances or scrolls the 40-cell buffer and is sent to the braille device.
- Pressing `Insert` in `keyboard_notifier_call()` flips into VC-browsing mode, snapshots/follows the foreground console cursor, and refreshes a 40-column slice of the current text console via `vc_refresh()`.
- While browsing, arrow keys and paging keys move the viewport, `Home` recenters it on the cursor, and `Insert` returns to console mode.
- `VT_UPDATE` reacts to VT switches: in console mode it clears the line buffer for a new VC; in browse mode it redraws the current viewport.
- `braille_unregister_console()` reverses the setup by unregistering notifiers and clearing `braille_co`.

## Dependencies
- Console and VT internals: `struct console`, `struct vc_data`, `screen_glyph`, `inverse_translate`, `fg_console`, `register_vt_notifier`.
- Keyboard/input infrastructure: `register_keyboard_notifier`, keycode constants like `KEY_INSERT`, and keyboard notifier event types.
- Selection and consolemap headers are included because the code interprets screen glyphs rather than raw bytes.
- Assumes an underlying serial-style console implementation whose `write` and optional `setup` methods drive the actual device.

## Integration Points
- The file is activated by the `console=brl,...` boot path described in Kconfig, implying integration with the kernel's console registration infrastructure.
- Its device protocol formatting is hardwired for a VisioBraille-compatible transport, not for generic braille hardware.
- The notifiers let it observe two existing subsystems rather than owning a dedicated input or rendering loop.

## Risks
- The implementation is explicitly device-specific; broader braille hardware support would require substantial protocol abstraction.
- State is mostly global and unsynchronized, which is acceptable for notifier-driven console code but creates fragility if multiple consoles or devices were ever introduced.
- `braille_options` is accepted by `braille_register_console()` but unused, signaling either incomplete extensibility or a legacy API shape.
- The one-line console mirror discards rich console state and most control sequences, so output fidelity is intentionally limited.

## Test/Build Signals
- Built only through `CONFIG_A11Y_BRAILLE_CONSOLE`.
- Runtime signals include audible mode-change beeps, visible redraws on the braille device, and successful activation only when a braille console is registered.
- The registration functions returning `1` on success align with the console registration convention used by the `console=brl` path.
