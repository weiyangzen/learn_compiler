# Research: sources/linux/drivers/auxdisplay/hd44780_common.h

## Purpose
Declares the shared HD44780 command-layer state and the exported common helper API used by multiple transport-specific character LCD drivers.

## Important APIs/data structures
- `DEFAULT_LCD_BWIDTH` and `DEFAULT_LCD_HWIDTH` provide default logical/internal widths for HD44780-compatible displays.
- `struct hd44780_common` holds interface width, buffer geometry, controller mode flags, low-level writer callbacks, and a transport-private backpointer.
- Function declarations cover all common rendering, control, custom-character, allocation, and teardown entry points.

## Control flow
- The header encodes the layering model: transport drivers populate `write_cmd`, `write_data`, and optionally `write_cmd_raw4`; the `charlcd` core then invokes the common helpers to drive controller behavior.
- Allocation helpers establish default geometry before transport drivers override them as needed.

## Dependencies
- Depends on `struct charlcd` and enums declared in `charlcd.h`.
- Consumed by `hd44780_common.c`, `hd44780.c`, and `panel.c`.

## Integration points
- Core contract between HD44780 transports and the common implementation.
- The `hd44780` backpointer allows transport-specific state to be recovered without exposing it through the generic charlcd API.

## Risks
- The structure exposes writable callback slots and geometry fields, so transport drivers can misconfigure the controller layer in subtle ways.
- There is no validation in the header itself for 4-bit transports beyond the documented `write_cmd_raw4` requirement.

## Test/build signals
- Compile-time coupling is strong: signature mismatches or missing declarations would break both GPIO and parport HD44780 backends.
- Runtime validation primarily occurs in `hd44780_common_init_display()` when it checks `ifwidth` and exercises the callback set.
