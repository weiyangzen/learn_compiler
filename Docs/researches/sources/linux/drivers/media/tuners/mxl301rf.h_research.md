# Research: sources/linux/drivers/media/tuners/mxl301rf.h

## Purpose
`mxl301rf.h` is the public configuration header for the MaxLinear MxL301RF I2C tuner driver.

## Important APIs and Data Structures
- `struct mxl301rf_config` contains a single `struct dvb_frontend *fe` pointer. The I2C driver's probe path uses it to attach tuner ops and store tuner private state on the frontend.

## Control Flow
There are no functions or conditional attach stubs in this header. Runtime binding is entirely through the I2C driver model and platform data consumed by `mxl301rf_probe()`.

## Dependencies
The header includes `<media/dvb_frontend.h>` for `struct dvb_frontend`. It is paired with the I2C driver implementation in `mxl301rf.c`.

## Integration Points
Parent bridge drivers instantiate an I2C client named `mxl301rf` and pass `struct mxl301rf_config` as platform data. The config must reference the frontend whose tuner ops should be replaced.

## Risks
The config has no fields for I2C address, reference clock, IF, or initialization options; those must be supplied through I2C instantiation and parent-specific setup. The implementation assumes the frontend pointer is valid, so callers must not pass missing or transient frontend storage.

## Test and Build Signals
Build coverage comes from compiling the MxL301RF I2C driver and any parent that provides this platform data. Runtime tests should verify probe attaches ops to the expected frontend and remove clears the same frontend's `tuner_priv`.
