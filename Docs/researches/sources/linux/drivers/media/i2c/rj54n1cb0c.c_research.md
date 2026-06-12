# Research: sources/linux/drivers/media/i2c/rj54n1cb0c.c

## Purpose

This file implements the Sharp RJ54N1CB0C CMOS image sensor as a legacy V4L2 I2C subdevice. It exposes a single source pad with selectable YUV, RGB565, and 10-bit Bayer media bus formats, manages sensor power through a clock plus optional GPIOs, and programs the sensor's banked I2C register map for clocking, scaling, crop, white balance, antiflicker, gain, and stream switching.

## Important APIs/data structures

- `struct rj54n1` is the main state object. It embeds `struct v4l2_subdev`, a V4L2 control handler, clock/GPIO handles, cached bank number, current format, crop rectangle, output dimensions, resize factor, and timing-generator clock rate.
- `struct rj54n1_datafmt` maps supported media bus codes to fixed colorspaces. `rj54n1_colour_fmts[]` is the advertised format list.
- `struct rj54n1_clock_div` caches sensor clock divider register values used by `rj54n1_set_clock()`.
- `struct rj54n1_reg_val` plus the `bank_4`, `bank_5`, `bank_7`, `bank_8`, and `bank_10` tables encode vendor initialization sequences.
- Low-level helpers `reg_read()`, `reg_write()`, `reg_set()`, and `reg_write_multiple()` hide bank select writes through register `0xff`.
- V4L2 entry points include pad ops for enum/get/set format and crop selection, video `s_stream`, core `s_power`, and optional advanced debug register access.

## Control flow

Probe requires platform data (`struct rj54n1_pdata`) and SMBus byte-data support. It allocates `struct rj54n1`, initializes V4L2 subdev and controls, seeds the default full-frame format and crop, obtains the clock and optional `powerup`/`enable` GPIOs, powers the device temporarily in `rj54n1_video_probe()`, verifies chip IDs `0x51:0x10`, programs IO polarity from platform data, then registers the async subdev.

Power-on asserts optional GPIOs and enables the external clock. Format setting lazily calls `rj54n1_reg_init()` if the sensor has just been powered and the external-clock bit is not set. `rj54n1_reg_init()` programs the PLL, fixed resize mode, gain, mirror/still mode, exposure and white-balance defaults, bank tables, reset release, and firmware flag. `rj54n1_set_fmt()` validates the requested code and size, writes output format selectors, and delegates geometry programming to `rj54n1_sensor_scale()`. Streaming only toggles the still/preview bit in `RJ54N1_STILL_CONTROL`.

## Dependencies

The driver depends on Linux I2C SMBus byte transactions, the V4L2 subdev/media controller APIs, V4L2 controls, `linux/clk.h`, GPIO descriptors, and board/platform data from `<media/i2c/rj54n1cb0c.h>`. It is not device-tree driven in this file; platform data supplies at least master clock frequency and IO polarity.

## Integration points

- Registers as an I2C driver named `rj54n1cb0c` with `MODULE_DEVICE_TABLE(i2c, rj54n1_id)`.
- Publishes one V4L2 async subdevice with VFLIP, HFLIP, GAIN, and AUTO_WHITE_BALANCE controls.
- Sensor output configuration is exposed through pad format and crop selection callbacks.
- Optional GPIO lines named `powerup` and `enable` integrate with board power sequencing.

## Risks

- The source snapshot contains a duplicated declaration of `struct i2c_client *client` inside `rj54n1_set_fmt()`, which is a compile-time redefinition error.
- Power management is legacy `.s_power` based rather than runtime PM; comments note that suspend/resume handling is incomplete.
- Geometry programming has many empirical constraints and long fixed sleeps (`230 ms`, `700 ms`), so mode switching can be slow and sensitive to undocumented sensor behavior.
- Crop position is not programmable; only centered crop/scale behavior is modeled.
- Register tables include opaque vendor values and duplicated addresses, so semantic review of image quality side effects is difficult.

## Test/build signals

Build coverage should include compiling this file with the target media I2C Kconfig option enabled, because the duplicated local declaration in `rj54n1_set_fmt()` should be caught immediately by `make drivers/media/i2c/`. Runtime smoke tests should verify chip detection, pad format enumeration, each media bus code, crop changes, control writes, and stream on/off across power cycles. No in-file selftests or KUnit tests are present.
