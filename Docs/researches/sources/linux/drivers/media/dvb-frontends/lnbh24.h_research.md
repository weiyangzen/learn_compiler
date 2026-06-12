# Research: sources/linux/drivers/media/dvb-frontends/lnbh24.h

## Purpose
This header declares support for the ST LNBH24 satellite LNB supply/control chip, implemented through the shared LNBP21/LNBH24 driver path.

## Important APIs and Data Structures
Macros define LNBH24 system register bits: overload flag, over-temperature flag, enable, voltage select, line length compensation, tone enable, tone transmit, and protection current limit. `lnbh24_attach()` binds the controller to an existing `dvb_frontend` with an I2C adapter, override-set/clear masks, and explicit I2C address.

## Control Flow
Callers attach the SEC controller after creating a DVB frontend. The implementation installs voltage/tone callbacks into `fe->ops`. When `CONFIG_DVB_LNBP21` is not reachable, the inline stub warns and returns `NULL`.

## Dependencies
The header depends on DVB frontend definitions and shares implementation with `lnbp21.c`, guarded by `CONFIG_DVB_LNBP21`.

## Integration Points
It integrates as the satellite equipment control power stage for demod/tuner frontends. Override masks allow board-specific forced bits in the chip system register.

## Risks
Because the implementation is controlled by `CONFIG_DVB_LNBP21`, enabling LNBH24 support depends on the shared driver option. Wrong override masks can force voltage/tone/protection bits into unsafe or nonfunctional states.

## Test and Build Signals
Build signal is availability of `lnbh24_attach()` through the LNBP21 driver. Runtime signal is successful attach and correct voltage/tone behavior through frontend SEC ops.
