# Research: sources/linux/drivers/auxdisplay/panel.c

## Purpose
Implements the legacy generic parallel-port front-panel driver that can drive an HD44780/KS0074-compatible LCD and scan a configurable keypad matrix, exposing them as `/dev/lcd` and `/dev/keypad`.

## Important APIs/data structures
- Large module-parameter set covering panel profile, keypad type, LCD type, geometry, protocol, charset, and exact pin wiring.
- `struct logical_input`: state machine for debounced keypad/key-combination handling, including press/repeat/release strings or callbacks.
- Global LCD state `lcd` and keypad state `keypad`, plus shared parport state `pprt`, `pprt_lock`, and `scan_timer`.
- LCD helpers `pin_to_bits()`, `panel_set_bits()`, `lcd_send_serial()`, `lcd_write_cmd_*()`, `lcd_write_data_*()`, and `lcd_init()`.
- Keypad pipeline `phys_scan_contacts()`, `panel_process_inputs()`, `panel_bind_key()`, `keypad_init()`, and `/dev/keypad` file operations.

## Control flow
- On parport attach, the driver resolves a built-in or module-parameter profile, decides whether LCD and/or keypad are enabled, selects the key profile, registers and claims the target parport, then initializes LCD first and keypad second.
- LCD setup allocates an `hd44780_common`-backed `charlcd`, chooses serial/parallel/TI transport callbacks, resolves pin-to-port masks, sets charset conversion if needed, and registers via `charlcd_register()`.
- Keypad setup builds logical-input entries from static signal profiles and starts a periodic timer. The timer samples physical contacts, debounces transitions through per-input state machines, injects strings into the keypad ring buffer, and flashes the LCD backlight when keys are active.
- Detach stops the timer, deregisters the keypad miscdevice, unregisters/frees the LCD, and releases the parport device.

## Dependencies
- Parport subsystem for both display and keypad access.
- `charlcd` core and `hd44780_common` command layer.
- Miscdevice, timers, wait queues, spinlocks, and userspace copy helpers.
- Numerous `CONFIG_PANEL_*` options and legacy profiles encoded in the file.

## Integration points
- Combines transport-specific LCD control with the shared charlcd core instead of implementing a separate display API.
- Exposes `/dev/keypad` as a simple string-producing miscdevice rather than using the input subsystem.
- Uses built-in keypad profiles (`old`, `new`, `nexcom`) to map physical contact combinations to textual key events.

## Risks
- The file carries explicit `FIXME`/`TODO` notes about dirty initialization and non-SMP-safe logical-input handling; this is a genuine maintenance risk.
- Huge global mutable state means only one instance is effectively supported and ordering bugs are easy.
- LCD and keypad can share parport pins, but collision checking is largely left to configuration correctness.
- The keypad interface is not integrated with modern input infrastructure and uses polling plus custom string protocols.

## Test/build signals
- Module parameters and built-in profiles are the main configuration surface; a successful attach creates `/dev/lcd` and/or `/dev/keypad`.
- The boot LCD banner and keypad-generated backlight flashes are strong runtime behavior signals.
- `module_parport_driver()` is the sole entry path, so the driver only activates when the configured parport appears.
