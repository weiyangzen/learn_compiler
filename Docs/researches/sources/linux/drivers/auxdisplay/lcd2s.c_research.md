# Research: sources/linux/drivers/auxdisplay/lcd2s.c

## Purpose
Implements support for Modtronix LCD2S character displays over I2C and exposes them through the generic `charlcd` core.

## Important APIs/data structures
- `struct lcd2s_data`: ties the `i2c_client` to the allocated `struct charlcd`.
- `lcd2s_wait_buf_free()`: polls the device’s status register until enough transmit FIFO space is available.
- Transport ops such as `lcd2s_print()`, `gotoxy()`, `home()`, `shift_*()`, `display()`, `cursor()`, `blink()`, `backlight()`, `clear_display()`, and `redefine_char()`.
- `lcd2s_ops`: the `charlcd_ops` implementation exported to the core.

## Control flow
- Probe first validates I2C capabilities, performs a simple responsiveness test by sending `DISPLAY_OFF`, allocates a `charlcd`, installs ops, reads required width/height properties, and registers with `charlcd_register()`.
- Most LCD commands first call one of the buffered-send helpers, which wait for the device’s internal command queue to have space.
- Custom glyph programming parses the same `LG...;` escape payload style used by other charlcd backends and sends a packed `DEF_CUSTOM_CHAR` command.
- Remove unregisters and frees the charlcd instance.

## Dependencies
- I2C SMBus byte reads/writes and raw `i2c_master_send()`.
- `charlcd` core for all userspace and higher-level message handling.
- Device properties `display-height-chars` and `display-width-chars`.

## Integration points
- Presents the LCD2S hardware as another `charlcd` transport, so `/dev/lcd` behavior matches other auxdisplay character devices.
- OF and I2C ID tables allow binding in firmware-described or board-file systems.

## Risks
- Several helper ops ignore return codes from individual command writes and always return success, so transient bus errors can be masked.
- Probe tests only a single command path, not every capability.
- The FIFO-space polling loop uses `mdelay(1)`, which is simple but can be inefficient under load.

## Test/build signals
- Probe fails early if the adapter lacks required SMBus support or the device does not respond to the initial command.
- Successful registration means the charlcd boot message path exercised initialization and basic write commands.
- OF-compatible `modtronix,lcd2s` and I2C device ID `lcd2s` are the binding signals.
