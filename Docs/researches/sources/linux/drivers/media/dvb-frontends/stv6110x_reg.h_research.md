# Research: sources/linux/drivers/media/dvb-frontends/stv6110x_reg.h

## Purpose

This header defines the eight-register STV6110x tuner map and field offsets/widths. It is the compile-time schema used by `stv6110x_priv.h` field macros and by `stv6110x.c` register cache indexing.

## Important APIs/data structures

- Register index macros include `STV6110x_CTRL1`, `STV6110x_CTRL2`, `STV6110x_TNG0`, `STV6110x_TNG1`, `STV6110x_CTRL3`, `STV6110x_STAT1`, `STV6110x_STAT2`, and `STV6110x_STAT3`.
- Each programmable field has paired `STV6110x_OFFST_*` and `STV6110x_WIDTH_*` macros.
- Important fields include `CTRL1_K`, `CTRL1_LPT`, `CTRL1_RX`, `CTRL1_SYN`, `CTRL2_CO_DIV`, `CTRL2_BBGAIN`, PLL divider fields in `TNG0/TNG1`, LPF field `CTRL3_CF`, and calibration/lock bits in `STAT1`.

## Control Flow

- The header has no runtime code. Its constants are consumed by `STV6110x_SETFIELD()` and `STV6110x_GETFIELD()` macro expansion.
- Register indexes select offsets into `struct stv6110x_state::regs`.

## Dependencies

- Depends on the naming convention expected by `stv6110x_priv.h`; field suffixes must match calls in `stv6110x.c`.
- No external headers are required beyond normal preprocessor support.

## Integration Points

- `stv6110x.c` uses the register indexes for I2C writes and reads and the field definitions for PLL, filter, gain, mode, clock-output divider, calibration, and lock status.
- The register map aligns with the default 8-byte image initialized in `st6110x_init_regs()`.

## Risks

- Incorrect offsets or widths would corrupt unrelated bits in the cached register image and hardware writes.
- Register indexes must remain 0 through 7 because write helpers reject `start + len > 8`.
- Status register fields are read back into the same cache used for write planning; accidental writes to read-only status bits could be introduced if the map is misused.

## Test/build signals

- Build signal: all field macro uses in `stv6110x.c` should resolve to paired width and offset macros.
- Runtime signal: VCO and RC calibration bits should clear during polling, and the lock bit should report through `tuner_get_status`.
- Static signal: default register image length and highest register index should remain consistent at 8 bytes.
