# Research: sources/linux/drivers/media/dvb-frontends/mn88473_priv.h

## Purpose
This private header defines the internal state and firmware name for the Panasonic MN88473 demodulator implementation.

## Important APIs/data structures
- `MN88473_FIRMWARE` names the required firmware file `dvb-demod-mn88473-01.fw`.
- `struct mn88473_dev` stores three I2C clients, three regmaps, the DVB frontend, maximum write length, active flag, and crystal clock.

## Control flow
There is no executable control flow. `mn88473.c` allocates this structure during probe, stores it as client data, uses it in every frontend callback, and tears it down in remove.

## Dependencies
It includes `<media/dvb_frontend.h>`, `<linux/int_log.h>`, `mn88473.h`, `<linux/math64.h>`, `<linux/firmware.h>`, and `<linux/regmap.h>`. These provide DVB state, integer-log CNR math, division helpers, firmware APIs, and register map support.

## Integration points
The private state binds the public config, firmware loader, regmap banks, and frontend callbacks into one object. The firmware macro is shared by runtime firmware request and module metadata.

## Risks
Client/regmap array indexes must remain aligned with hardware bank addresses. `active` gates tune/status access and must match power/firmware state. `i2c_wr_max` controls firmware chunk size and must not be set to an unusably small value.

## Test/build signals
Build signals are successful compilation of `mn88473.c` with this header. Runtime signals include all regmaps initialized, firmware found by the declared name, active state transitions on init/sleep, and clean release of clients/regmaps during remove.
