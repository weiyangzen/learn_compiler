# Research: sources/linux/drivers/net/wireless/ti/wl18xx/io.h

## Purpose
Declares wl18xx top-register halfword IO helpers.

## Important APIs and Data Structures
- `wl18xx_top_reg_write` writes a 16-bit value to an aligned top-register halfword.
- `wl18xx_top_reg_read` reads a 16-bit value from an aligned top-register halfword.
- Both are marked `__must_check` to force callers to handle hardware IO failures.

## Control Flow
No executable flow exists in the header. Implementations in `io.c` perform read-modify-write over 32-bit wlcore IO.

## Dependencies
- Relies on `struct wl1271` being visible to including C files.
- Uses kernel `__must_check` annotation.

## Integration Points
Included by wl18xx boot/setup code that needs PRCM/top-register access, especially clock and IRQ configuration.

## Risks
- Ignoring return values would be a boot-sequence correctness issue; `__must_check` mitigates this at compile time.
- Prototype changes must remain synchronized with `io.c` and callers.

## Test/Build Signals
- Compiler warnings/errors should catch ignored return values and prototype mismatches.
- Runtime validation is indirect through successful boot register programming.
