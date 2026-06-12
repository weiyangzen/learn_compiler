# Research: sources/linux/drivers/media/dvb-frontends/lgs8gl5.h

## Purpose
Declares the small public interface for the standalone LGS-8GL5 DMB-TH demodulator driver.

## Important APIs and Data Structures
`struct lgs8gl5_config` contains only `demod_address`, the chip I2C address. `lgs8gl5_attach()` accepts that config and an I2C adapter and returns a DVB frontend when the driver is enabled and hardware is found.

## Control Flow
The header contains only Kconfig-gated attach selection. With `CONFIG_DVB_LGS8GL5` reachable, the real attach function is declared; otherwise an inline stub warns and returns `NULL`.

## Dependencies
Includes `<linux/dvb/frontend.h>` for frontend types and relies on kernel I2C declarations in consumers for `struct i2c_adapter`.

## Integration Points
Used by board drivers selecting the older dedicated LGS8GL5 driver rather than the broader `lgs8gxx` family driver.

## Risks
The public config has no fields for TS mode, IF, or tuner behavior, so hardware designs that need those controls must rely on fixed assumptions in the C file or use a different driver.

## Test and Build Signals
Compile-time signal is the enabled/disabled attach path. Runtime signal is a non-NULL frontend and successful register access at `demod_address`.
