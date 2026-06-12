# Research: sources/linux/drivers/tty/tty_baudrate.c

## Purpose

`tty_baudrate.c` converts between termios baud-rate bit encodings and numeric speeds. It provides helpers for reading output/input baud rates from `struct ktermios` and for encoding actual driver-selected speeds back into termios flags and `c_ispeed`/`c_ospeed`.

The file exists so TTY drivers and core code share one implementation of legacy POSIX baud constants, extended baud constants, and `BOTHER` arbitrary-speed handling.

## Important APIs/Data Structures

`baud_table[]` maps termios baud indexes to numeric `speed_t` values. `baud_bits[]` maps the same indexes to `B*` termios bit constants. Both arrays have SPARC-specific layouts for the high-speed entries.

`n_baud_table` stores `ARRAY_SIZE(baud_table)` and bounds index conversion.

`tty_termios_baud_rate(const struct ktermios *termios)` returns the output speed, honoring `BOTHER` by returning `c_ospeed`, handling `CBAUDEX`, and returning 0 for invalid indexes.

`tty_termios_input_baud_rate(const struct ktermios *termios)` returns the input speed. `B0` in the input-speed field means "use output speed"; `BOTHER` means `c_ispeed`.

`tty_termios_encode_baud_rate(struct ktermios *termios, speed_t ibaud, speed_t obaud)` writes exact numeric speeds to `c_ispeed` and `c_ospeed`, then encodes the closest suitable `CBAUD` and input-baud bits, falling back to `BOTHER` when no acceptable standard rate matches.

`tty_encode_baud_rate(struct tty_struct *tty, speed_t ibaud, speed_t obaud)` is a convenience wrapper for `tty->termios`.

## Control Flow

Decode helpers mask out the relevant baud bits, special-case `BOTHER`, adjust extended baud indexes by clearing `CBAUDEX` and adding 15, then index `baud_table[]` if in range.

Input decode first extracts the input baud field by shifting `c_cflag` by `IBSHIFT`. If that field is `B0`, the function delegates to output baud decoding.

Encoding begins by treating `obaud == 0` as carrier drop and forcing `ibaud` to 0. It stores the exact speeds in `c_ispeed` and `c_ospeed`, detects whether the caller/user had explicitly specified an input baud, and computes a 2 percent tolerance window using `baud/50`.

If the existing termios requested `BOTHER`, the tolerance is narrowed to exact matching for that side. The function clears old output and input baud bits, scans every standard baud entry, and records matches within tolerance. It sets output bits for output matches, sets input bits only when input differs or was explicitly requested, and uses `BOTHER` bits for either side with no standard match.

`tty_encode_baud_rate()` simply passes `tty->termios` to the lower-level encoder and therefore requires the caller to hold the TTY termios lock as documented.

## Dependencies

The file depends on termios constants and bit layout (`CBAUD`, `CBAUDEX`, `BOTHER`, `IBSHIFT`, `B*` constants), `struct ktermios`, `struct tty_struct`, and export macros.

It includes internal `tty.h` but primarily uses public TTY/termios types. Architecture-specific termios layouts are handled with `#ifdef __sparc__`.

The helpers are exported: `tty_termios_baud_rate()` uses `EXPORT_SYMBOL`, while `tty_termios_input_baud_rate()`, `tty_termios_encode_baud_rate()`, and `tty_encode_baud_rate()` use GPL exports or internal declaration through `tty.h`.

## Integration Points

TTY drivers call decode helpers to interpret requested speeds and call encode helpers when reporting the actual speed selected by hardware.

TTY ioctl and termios update paths rely on these helpers to preserve compatibility with legacy `Bxxxx` constants while supporting arbitrary speeds through `BOTHER`.

`tty_termios_input_baud_rate()` is declared in the internal TTY header for use by other TTY core files.

## Risks

The baud tables must stay synchronized with architecture termios definitions. A mismatch maps user-visible `B*` constants to wrong numeric speeds.

The tolerance-based encoding is compatibility-sensitive. Too wide a tolerance can report a standard rate for a materially different hardware speed; too narrow a tolerance can force `BOTHER` and surprise legacy applications.

Input-baud encoding intentionally avoids setting input bits when input and output match and the user did not request separate input speed. Changing that behavior can affect old applications that inspect termios flags.

Integer arithmetic around `baud/50` and `obaud +/- oclose` assumes sane nonnegative `speed_t` values and table sizes. Very unusual speed values should still fall back to `BOTHER`.

## Test/Build Signals

Build coverage should include SPARC and non-SPARC termios layouts if possible.

Unit-style tests can validate every `baud_table[]`/`baud_bits[]` entry round-trips through decode and encode, `BOTHER` returns/stores exact `c_[io]speed`, input `B0` follows output speed, and invalid extended indexes return 0.

Driver-level runtime signals include correct reported baud after hardware quantization, correct hangup behavior for `B0`, and stable termios flags when input and output speeds are equal versus intentionally distinct.
