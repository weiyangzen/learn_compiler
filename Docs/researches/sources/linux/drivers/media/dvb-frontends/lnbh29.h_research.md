# Research: sources/linux/drivers/media/dvb-frontends/lnbh29.h

## Purpose
This header declares the public interface for the STMicroelectronics LNBH29 LNB supply/control driver.

## Important APIs and Data Structures
`LNBH29_DATA_COMP` configures compensation for very low ESR or ceramic capacitors. `struct lnbh29_config` carries the I2C address and base DATA register configuration. `lnbh29_attach()` attaches the controller to a DVB frontend.

## Control Flow
Board code calls attach with a populated config and I2C adapter. The disabled-driver stub logs a Kconfig warning and returns `NULL`.

## Dependencies
The header includes Linux I2C and DVB frontend types and is implemented by `lnbh29.c`.

## Integration Points
It integrates as an SEC voltage provider for satellite frontends, replacing the frontend's voltage control callback.

## Risks
Only one public config bit is documented; other DATA register bits must be handled carefully by callers if used. Address convention must match the implementation.

## Test and Build Signals
Kconfig reachability controls the real attach. Runtime signal is successful attach and valid voltage switching through `fe->ops.set_voltage`.
