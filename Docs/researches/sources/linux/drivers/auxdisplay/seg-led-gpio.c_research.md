# Research: sources/linux/drivers/auxdisplay/seg-led-gpio.c

## Purpose
Implements a simple GPIO-backed single-character 7-segment display driver on top of the generic `linedisp` core.

## Important APIs/data structures
- `struct seg_led_priv`: embeds a `linedisp`, delayed work, and a GPIO array for the segment lines.
- `seg_led_update()`: converts the current display character into segment bits and drives the GPIO array.
- `seg_led_linedisp_get_map_type()` / `seg_led_linedisp_update()`: connect the hardware to the `linedisp` core with a 7-segment map.

## Control flow
- Probe allocates state, retrieves the `"segment"` GPIO array, validates that there are 7 or 8 lines, and registers a one-character `linedisp`.
- When the `linedisp` message changes, the core calls `update()`, which schedules immediate delayed work.
- The work function maps the first visible character and pushes the bit pattern to the GPIO array.
- Remove cancels work and unregisters the line display.

## Dependencies
- GPIO descriptor array API, delayed work, and `linedisp`.
- `map_to_7segment.h` for glyph conversion.

## Integration points
- Exposes a sysfs-driven message interface consistent with other line-display drivers.
- Supports hardware with an optional decimal-point GPIO by allowing 8 descriptors, although the point is not mapped.

## Risks
- Only the first character of `linedisp->buf` is rendered; longer messages depend entirely on the `linedisp` scrolling/selection logic.
- Decimal point support is explicitly absent even if hardware exposes the extra GPIO.
- GPIO order must match the expected bit order for the segment map.

## Test/build signals
- Probe rejects GPIO arrays smaller than 7 or larger than 8, which is a direct hardware-description validation.
- Successful registration yields a `linedisp.N` device and visible segment response to sysfs message writes.
