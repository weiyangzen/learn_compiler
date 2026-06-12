# Research: sources/linux/drivers/media/tuners/mt20xx.h

## Purpose
`mt20xx.h` is the public attachment header for legacy Microtune MT20xx-family tuners handled by `mt20xx.c`.

## Important APIs and Data Structures
- `microtune_attach()` attaches a Microtune tuner to a `dvb_frontend` using an I2C adapter and address.
- The disabled inline stub logs that the driver is disabled by Kconfig and returns `NULL`.
- No public configuration struct is defined; callers provide only frontend, adapter, and I2C address.

## Control Flow
The header only selects the real attach symbol or the disabled stub based on `CONFIG_MEDIA_TUNER_MT20XX`. Chip detection and tuner-op installation happen in `mt20xx.c`.

## Dependencies
It includes `<linux/i2c.h>` and `<media/dvb_frontend.h>`. It depends on Kconfig reachability and on callers handling a possibly absent tuner module.

## Integration Points
Analog/DVB bridge drivers include this header and call `microtune_attach()`. The implementation later fills `fe->ops.tuner_ops` based on detected MT2032 or MT2050 hardware.

## Risks
Because there is no config struct, behavior is governed by implementation defaults and module parameters rather than per-board data. A disabled Kconfig build compiles callers but attach returns `NULL`, so attach failure paths are required.

## Test and Build Signals
Compile both enabled and disabled Kconfig states. Runtime attach tests should verify that the frontend's tuner ops are populated only after successful chip detection.
