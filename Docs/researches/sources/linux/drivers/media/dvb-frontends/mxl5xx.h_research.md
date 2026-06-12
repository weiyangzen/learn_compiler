# Research: sources/linux/drivers/media/dvb-frontends/mxl5xx.h

## Purpose
This header defines the board-facing contract for the MaxLinear MxL5xx Hydra DVB-S/S2 tuner-demodulator driver. It lets other DVB adapter drivers describe the chip instance and attach individual demod/tuner frontend objects without depending on the internal implementation in `mxl5xx.c`.

## Important APIs/Data Structures
`struct mxl5xx_cfg` carries the chip I2C address, Hydra device type, crystal capacitance and clock configuration, TS clock preference, optional in-memory firmware pointer/length, and an optional `fw_read` callback with private data for platform-specific firmware delivery. The exported API is `mxl5xx_attach(struct i2c_adapter *i2c, struct mxl5xx_cfg *cfg, u32 demod, u32 tuner, int (**fn_set_input)(struct dvb_frontend *, int))`.

## Control Flow
The header has no executable control flow beyond the Kconfig guard. If `CONFIG_DVB_MXL5XX` is reachable, it declares the real attach function. Otherwise, it provides a static inline stub that logs that the driver is disabled and returns `NULL`.

## Dependencies
It includes Linux type and I2C declarations plus `media/dvb_frontend.h`. It depends on the implementation file for attach behavior and on local Hydra enum values for the meaning of `type`, though it deliberately keeps the public struct simple.

## Integration Points
Board drivers include this header, populate `struct mxl5xx_cfg`, call `mxl5xx_attach()` once per demod path, and receive a `dvb_frontend` plus a function pointer for changing input/tuner selection. The Kconfig stub keeps callers buildable when the driver is not compiled.

## Risks
The firmware interface is flexible but underspecified in the header: callers must know whether to provide a full firmware buffer or a reader capable of filling the expected internal buffer size. Numeric fields such as `type`, `cap`, `clk`, and `ts_clk` are not range-checked until implementation paths run on hardware.

## Test/Build Signals
Successful compile depends on `CONFIG_DVB_MXL5XX` visibility and compatible callers. Runtime validation is indirect through `mxl5xx_attach()` returning a non-NULL frontend and the returned `fn_set_input` pointer being valid.
