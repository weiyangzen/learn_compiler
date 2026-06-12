# Research: sources/linux/drivers/media/dvb-frontends/lnbp21.h

## Purpose
This header defines the public interface and system register bits for the LNBP21 satellite LNB supply/control IC.

## Important APIs and Data Structures
Macros define overload, over-temperature, enable, voltage select, line length compensation, tone enable, current limit, and protection mode bits. `lnbp21_attach()` attaches an LNBP21 controller to a DVB frontend with override-set and override-clear masks.

## Control Flow
Board code attaches this SEC controller after creating the demod frontend. If the driver is disabled, the inline stub warns and returns `NULL`.

## Dependencies
The header includes DVB frontend types and is implemented by `lnbp21.c`.

## Integration Points
It integrates with satellite frontends through SEC callbacks for voltage, high-voltage compensation, and tone control.

## Risks
Override masks operate directly on hardware register bits. Mistakes can disable LNB power, force wrong polarization voltage, or alter current limiting.

## Test and Build Signals
Kconfig reachability controls the real attach. Runtime signal is successful attach plus correct I2C writes when frontend SEC ops are called.
