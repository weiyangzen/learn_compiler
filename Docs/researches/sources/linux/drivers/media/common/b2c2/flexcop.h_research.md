# Research: sources/linux/drivers/media/common/b2c2/flexcop.h

## Purpose
This private FlexCop header centralizes common inclusion and debug logging macros for all FlexCop chip source files.

## Important APIs/Data Structures
- Includes `flexcop-common.h`, which supplies the main device structures and declarations used by these C files.
- Declares external `b2c2_flexcop_debug`.
- Defines `dprintk()` and topic-specific wrappers: `deb_info`, `deb_tuner`, `deb_i2c`, `deb_ts`, `deb_sram`, `deb_rdump`, and `deb_i2c_dump`.
- `FC_LOG_PREFIX` sets the common logging prefix.

## Control Flow
There is no runtime flow in this header. At compile time, `CONFIG_DVB_B2C2_FLEXCOP_DEBUG` controls whether `dprintk()` conditionally calls `printk()` based on the debug bitmask or compiles down to `no_printk()`.

## Dependencies
- Depends on `flexcop-common.h` for shared FlexCop definitions.
- Uses kernel logging helpers and the module parameter defined in `flexcop.c`.
- Requires debug bit definitions in source comments and caller discipline for log-level bits.

## Integration Points
Every listed FlexCop C file includes this header. Debug output from I2C, TS, SRAM, register dumps, and tuner paths is gated by this common macro layer and the `debug` module parameter.

## Risks
- Debug calls are compiled out unless the debug Kconfig option is enabled, so runtime `debug=` cannot enable missing instrumentation.
- Macros accept variadic arguments directly and do not add prefixes themselves; callers must format useful messages.
- Because this is a private header, changes can affect all FlexCop common and bus-specific files that include `flexcop-common.h`.

## Test/Build Signals
- Build signal: enabling or disabling `CONFIG_DVB_B2C2_FLEXCOP_DEBUG` should compile both macro branches.
- Runtime signal: with debug support enabled, setting bitmask values should selectively expose info, tuner, I2C, TS, SRAM, register dump, or I2C dump logs.
