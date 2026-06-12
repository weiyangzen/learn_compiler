# Research: sources/linux/drivers/media/i2c/s5kjn1.c

## Purpose

This file implements a V4L2 subdevice driver for the Samsung S5KJN1 raw image sensor. It uses CCI/regmap access, runtime PM, 4-lane MIPI CSI-2, a 24 MHz input clock, optional regulators, flip-dependent Bayer order, and two high-resolution modes: 4080x3072 and 8160x6144.

## Important APIs/data structures

- `struct s5kjn1` stores device resources, CCI regmap, MCLK, reset GPIO, optional individual regulators, V4L2 subdev/media pad, controls, and selected mode.
- `struct s5kjn1_mode` describes geometry, HTS, VTS, default exposure, exposure margin, and the register list.
- `s5kjn1_supported_modes[]` contains 4080x3072 at 30 fps and 8160x6144 at 10 fps.
- `init_array_setting[]` and per-mode register arrays program sensor initialization and mode state.
- Controls include link frequency, pixel rate, hblank, vblank, analogue gain, exposure, test pattern, HFLIP, and VFLIP.
- Stream ops use `enable_streams` and `disable_streams` pad operations plus `v4l2_subdev_s_stream_helper`.

## Control flow

Probe initializes CCI regmap, gets a 24 MHz MCLK, validates a 4-lane CSI-2 endpoint and link frequency, gets reset GPIO and optional regulators, powers the sensor, reads chip ID `0x38e1`, initializes controls, finalizes subdev state, enables runtime PM, and registers the sensor subdevice. Streaming resumes runtime PM, writes page/version/reset setup, sends init and mode register arrays, applies controls, writes `S5KJN1_REG_CTRL_MODE` to start streaming, and autosuspends on stream stop.

Control changes update exposure range when VBLANK changes. If powered, controls write analogue gain, exposure, VTS, orientation, or test pattern registers. Format selection finds the nearest supported mode, updates timing/exposure control ranges, and stores the active pad format.

## Dependencies

The driver depends on `v4l2-cci`, runtime PM, V4L2 controls/subdev/fwnode APIs, optional regulator framework supplies (`afvdd`, `vdda`, `vddd`, `vddio`), reset GPIO, a 24 MHz clock, and a device-tree/fwnode CSI-2 endpoint with 4 lanes and matching link frequency.

## Integration points

- Registers as I2C driver `s5kjn1` with OF compatible `samsung,s5kjn1`.
- Exposes one camera sensor entity and one source pad.
- Uses `v4l2_async_register_subdev_sensor()` and media entity link validation.
- Advertises one link frequency, 700 MHz, with pixel rate derived from 4 lanes and 10 bits per sample.

## Risks

- The source snapshot contains build-blocking duplicated fragments: an extra argument in `__v4l2_ctrl_modify_range()` inside `s5kjn1_set_ctrl()` and a duplicated declaration line for `struct v4l2_fwnode_endpoint bus_cfg` in `s5kjn1_check_hwcfg()`.
- `s5kjn1_get_selection()` sets `sel->r.height = s5kjn1->mode->width`, likely a height/width typo also seen in the similar S5K3M5 driver.
- Regulator supplies are optional; platforms without them rely on board-level always-on power.
- Only one link frequency and exactly 4 CSI-2 lanes are supported.
- Large opaque register arrays make mode validation hardware-dependent.

## Test/build signals

A normal focused build should catch the duplicated declaration and wrong `__v4l2_ctrl_modify_range()` call shape. Runtime validation should cover chip ID read, endpoint lane/link-frequency rejection, optional regulator combinations, both supported modes, vblank/exposure range updates, flip-dependent Bayer codes, stream start/stop, runtime PM autosuspend, and test-pattern programming.
