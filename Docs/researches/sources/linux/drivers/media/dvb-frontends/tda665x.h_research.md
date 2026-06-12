# Research: sources/linux/drivers/media/dvb-frontends/tda665x.h

## Purpose
`tda665x.h` defines the board configuration and attach API for the TDA665x tuner driver.

## Important APIs and Data Structures
`struct tda665x_config` carries tuner name, I2C address, min/max frequency values, frequency offset, reference multiplier, and reference divider. `tda665x_attach()` installs tuner ops on an existing frontend.

## Control Flow
The header conditionally declares `tda665x_attach()` when `CONFIG_DVB_TDA665x` is reachable; otherwise it provides a disabled-driver warning stub returning `NULL`.

## Dependencies
It assumes DVB frontend and I2C adapter types are visible through includer context or related headers. The implementation uses the config fields directly to compute PLL divisors.

## Integration Points
Board drivers fill the config with tuner-specific reference values, attach to a demodulator frontend, and rely on DVB core to call tuner `.set_params` during tuning.

## Risks
The config does not encode units in field names beyond convention, making wrong frequency or reference units easy. Min/max semantics must match the implementation, which appears suspicious in `tda665x.c`.

## Test and Build Signals
Compile both Kconfig paths. Runtime signals are successful attach, tuner info populated from config, PLL lock after tune, and cached frequency matching the requested channel.
