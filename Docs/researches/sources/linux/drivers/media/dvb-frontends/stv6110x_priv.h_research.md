# Research: sources/linux/drivers/media/dvb-frontends/stv6110x_priv.h

## Purpose

This private header contains internal helpers for the STV6110x tuner implementation: debug levels, logging macro, bit-field manipulation macros, numeric helper macros, polling constants, reference-clock shortcuts, and the private state structure.

## Important APIs/data structures

- Debug level macros `FE_ERROR`, `FE_NOTICE`, `FE_INFO`, `FE_DEBUG`, and `FE_DEBUGREG` feed the `dprintk()` macro controlled by the `verbose` module parameter in `stv6110x.c`.
- `STV6110x_SETFIELD()` and `STV6110x_GETFIELD()` manipulate cached register fields using width and offset macros from `stv6110x_reg.h`.
- `MAKEWORD16`, `LSB`, and `MSB` help compose and split PLL divider values.
- `TRIALS`, `R_DIV()`, `REFCLOCK_kHz`, and `REFCLOCK_MHz` support calibration loops and frequency calculations.
- `struct stv6110x_state` stores the frontend, I2C adapter, public config pointer, 8-byte register cache, and devctl pointer.

## Control Flow

- This header has macro-only control flow. `stv6110x.c` expands the field macros during frequency, bandwidth, mode, gain, and clock-divider programming.
- The reference-clock macros assume the local variable name `stv6110x` exists in the calling function.

## Dependencies

- Depends on `stv6110x_reg.h` naming conventions: every field passed to `STV6110x_SETFIELD` or `GETFIELD` must have matching `STV6110x_OFFST_*` and `STV6110x_WIDTH_*` macros.
- Depends on `struct dvb_frontend`, `struct i2c_adapter`, and `struct stv6110x_config` declarations from included contexts.
- The `dprintk()` macro depends on a translation-unit variable named `verbose`.

## Integration Points

- Only `stv6110x.c` should include this private header.
- Register cache layout in `struct stv6110x_state::regs[8]` aligns with `STV6110x_CTRL1` through `STV6110x_STAT3` constants.
- The devctl pointer links internal state to the public callback table returned by direct attach or I2C-client lookup.

## Risks

- Macros are not type-safe and evaluate arguments in-place; unexpected expressions can cause subtle bugs.
- `REFCLOCK_kHz` and `REFCLOCK_MHz` rely on a specific local variable name, which makes reuse outside current functions fragile.
- Field macro misuse can shift values beyond field width because `STV6110x_SETFIELD()` does not mask `val` before shifting except through the destination mask.
- `dprintk()` formatting depends on the caller passing a valid format and arguments, with no compile-time wrapper function checking beyond normal macro expansion.

## Test/build signals

- Build signal: all uses in `stv6110x.c` should compile with the expected local `stv6110x` and global `verbose` identifiers.
- Static signal: every field passed to the set/get macros should have matching offset and width definitions in `stv6110x_reg.h`.
- Runtime signal: correct PLL, LPF, gain, and mode behavior indicates the field macros are updating cached registers as intended.
