# Research: sources/linux/drivers/media/dvb-frontends/lgdt330x.h

## Purpose
Declares the public configuration and attach interface for LGDT3302/LGDT3303 VSB/QAM demodulators.

## Important APIs and Data Structures
`lg_chip_type` selects `LGDT3302` or `LGDT3303`. `struct lgdt330x_config` carries the chip type, MPEG serial/parallel selection, optional RF input callback, optional TS setup callback, LGDT3303 clock polarity flip mode, and a driver-filled `get_dvb_frontend` callback for I2C-client integration. `lgdt330x_attach()` binds a demod address to an I2C adapter.

## Control Flow
There is no device logic in the header. The Kconfig gate either declares the real attach function or provides an inline stub that warns and returns `NULL` when the driver is not reachable.

## Dependencies
Includes `<linux/dvb/frontend.h>` for `struct dvb_frontend` and DVB constants. The function signature also uses `struct i2c_adapter` and `struct i2c_client`, relying on declarations available through included kernel headers in consuming code.

## Integration Points
Board drivers use this header to configure demod chip type, RF connector switching, MPEG transport behavior, and legacy attach.

## Risks
The callback fields are board-specific and unvalidated by the header. Choosing the wrong chip type or serial MPEG bit can result in a successfully built but unusable frontend.

## Test and Build Signals
Compilation verifies Kconfig reachability and type compatibility. Runtime signal is a non-NULL frontend from `lgdt330x_attach()` and successful callback use during tuning.
