# Research: sources/linux/drivers/media/tuners/tuner-simple.h

## Purpose
Declares the attach API for the generic simple tuner driver and provides a disabled-driver stub.

## Important APIs/Data Structures
The only public API is `simple_tuner_attach(struct dvb_frontend *fe, struct i2c_adapter *i2c_adap, u8 i2c_addr, unsigned int type)`. The `type` argument indexes the global tuner database.

## Control Flow
When `CONFIG_MEDIA_TUNER_SIMPLE` is reachable, callers link to the implementation. Otherwise the inline stub logs a Kconfig-disabled warning and returns `NULL`.

## Dependencies
Includes Linux I2C and DVB frontend headers. It also depends indirectly on tuner type IDs from media tuner headers used by callers.

## Integration Points
Board drivers use this header to attach a four-byte PLL-style tuner to an existing frontend. Passing `i2c_adap == NULL` is meaningful for flows that use `.calc_regs` rather than direct I2C writes.

## Risks
The header cannot validate `type`; invalid values are caught only in `tuner-simple.c`. Disabled-driver stubs require callers to handle `NULL` gracefully.

## Test/Build Signals
Compile both enabled and disabled configurations. Runtime attach tests should cover direct I2C and calc-register-only attachment modes.
