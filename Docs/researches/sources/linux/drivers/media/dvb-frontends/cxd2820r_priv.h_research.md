# Research: sources/linux/drivers/media/dvb-frontends/cxd2820r_priv.h

## Purpose

`cxd2820r_priv.h` is the internal contract shared by `cxd2820r_core.c` and the DVB-C, DVB-T, and DVB-T2 mode files. It defines the private state, register table format, constants, and all cross-file helper prototypes.

## Important APIs/data structures

- `struct reg_val_mask` represents a register write with an optional bit mask. The high register bits encode which regmap/register bank to use.
- `CXD2820R_CLK` is the 41 MHz reference used for IF frequency conversions.
- `struct cxd2820r_priv` stores two I2C clients, two regmaps, parent I2C adapter, `dvb_frontend`, TS/AGC/spectrum config, BER counters, GPIO state/chip, current delivery system, and last-tune-failed state.
- Prototypes expose the implemented table-write helper, additional single/bulk register helpers that are declared but not defined in this scoped source set, and per-mode C/T/T2 operations.

## Control flow

The header has no executable flow, but it defines how flow is split: core dispatch calls mode-specific functions declared here, while mode files call core register helpers and use shared private state. Conditional `CONFIG_GPIOLIB` fields let the same state support GPIO chip registration or static GPIO configuration.

## Dependencies

It depends on DVB frontend headers, integer log/math helpers, regmap, GPIO driver APIs, and the public `cxd2820r.h`. Because it is private, it assumes all including files are part of the same driver build.

## Integration points

All CXD2820R implementation files include this header. `struct cxd2820r_priv` is assigned to `fe.demodulator_priv`, making it the common object passed through DVB frontend callbacks. The mode prototypes define the interface boundary between dispatch code and delivery-system-specific code.

## Risks

- The duplicate prototype for `cxd2820r_wr_regs()` and the declared-but-not-defined single/bulk register helpers can confuse maintenance or static-analysis output.
- Register bank selection via encoded `u32 reg` values is compact but easy to misuse.
- Fields like `post_bit_error`, `ber_running`, and `delivery_system` are shared across modes, so mode transitions must reset them consistently.
- GPIO state is cached in memory and only written when changed; external hardware changes are not observed.

## Test/build signals

Compile all four CXD2820R source files together and with `CONFIG_GPIOLIB` toggled. Runtime validation is indirect: register helpers address both banks correctly, mode files link against the prototypes, GPIO operations update the cached state, and BER/status values remain coherent across C/T/T2 retunes.
