# Research: sources/linux/drivers/auxdisplay/hd44780_common.c

## Purpose
Supplies the common command-level implementation for HD44780-compatible character LCDs. It converts generic `charlcd` operations into controller commands, handles initialization sequencing, cursor addressing, mode flags, and CGRAM custom-character programming.

## Important APIs/data structures
- `struct hd44780_common` from the companion header carries bus width, internal/hardware line widths, mode flags, and low-level command/data writers.
- Exported helpers include `hd44780_common_print()`, `gotoxy()`, `clear_display()`, `init_display()`, `shift_*()`, mode toggles, `redefine_char()`, and allocation wrappers.
- Internal helpers `long_sleep()`, `hd44780_common_set_mode()`, and `hd44780_common_set_function()` centralize timing and command composition.

## Control flow
- `hd44780_common_init_display()` performs the power-on sequence from the controller datasheet: repeated function-set writes, optional 4-bit transition, final function configuration, display-mode setup, backlight restoration, entry-mode programming, and clear/home.
- Rendering paths are thin: `print()` writes data if still inside logical buffer width, `gotoxy()` translates logical coordinates into DDRAM addresses, and clear/home reestablish cursor position.
- Mode-control entry points update flag bits and immediately emit the matching controller command.
- `redefine_char()` parses the `LG...;` escape payload into eight bytes and writes them into CGRAM before restoring the DDRAM cursor.

## Dependencies
- Built on `charlcd.h` for abstract operations and flag definitions.
- Requires a transport-specific low-level writer installed by drivers such as `hd44780.c` or `panel.c`.
- Uses core helpers such as `hex_to_bin()` and sleep scheduling.

## Integration points
- Shared by multiple transport drivers, keeping controller semantics out of GPIO/parport/I2C-specific code.
- Exported symbols make it a reusable library-style module inside the auxdisplay subsystem.

## Risks
- Initialization and operation timing is fixed and intentionally conservative; faster transports still pay the latency cost.
- Logical-to-physical address translation depends on `bwidth` and `hwidth` being configured correctly by the transport driver.
- Custom-character parsing ignores non-hex characters rather than treating them as fatal input errors.

## Test/build signals
- Returns `-EINVAL` if `ifwidth` is not 4 or 8, which is a direct contract check for transport drivers.
- Exported symbols and module metadata indicate intended reuse by multiple modules.
- Successful boot-banner output from `charlcd_register()` exercises init, write, cursor, and possibly clear/home paths.
