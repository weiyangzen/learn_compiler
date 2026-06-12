# Research: sources/linux/drivers/media/v4l2-core/v4l2-i2c.c

## Purpose
This file provides V4L2 helper functions for I2C-backed sub-devices. It initializes subdev structures from I2C clients, creates and registers new I2C subdev clients for bridge drivers, unregisters explicitly created clients, exposes subdev I2C addresses, and supplies tuner probe-address lists.

## Important APIs/data structures
- `v4l2_i2c_subdev_init()` initializes a `struct v4l2_subdev`, marks it as I2C, assigns owner/device pointers, cross-links client and subdev driver data, and sets the subdev name.
- `v4l2_i2c_subdev_set_name()` formats names as driver/device plus adapter id and address.
- `v4l2_i2c_new_subdev_board()` loads an I2C module, creates or scans an I2C client, verifies driver binding, gets the resulting V4L2 subdev, and registers it to a `struct v4l2_device`.
- `v4l2_i2c_new_subdev()` builds a minimal `struct i2c_board_info` wrapper around `v4l2_i2c_new_subdev_board()`.
- `v4l2_i2c_subdev_unregister()` unregisters explicitly created I2C clients that are not firmware-described.
- `v4l2_i2c_subdev_addr()` returns the client address or `I2C_CLIENT_END`.
- `v4l2_i2c_tuner_addrs()` returns static address lists for radio, demodulator, TV, or TV-with-demod probing.

## Control flow
Subdev initialization is straightforward: call common subdev init, set the I2C flag, copy the I2C driver's owner module, set `sd->dev`, connect `sd` to `client` in both directions, and format the name.

New-subdev creation requests the named I2C module before creating the client so that the driver is likely bound by the time the helper checks `i2c_client_has_driver()`. Address zero with probe addresses uses scanned-device creation; otherwise it creates a client at the specified address. Once a driver is bound, the helper temporarily pins the I2C driver module, retrieves `i2c_get_clientdata()` as the V4L2 subdev, registers it with the V4L2 device, releases the temporary pin, and unregisters the client on failure.

## Dependencies
The file depends on Linux I2C core APIs, module loading, firmware-node property checks, and V4L2 device/subdev helpers. It is called from `v4l2-device.c` during unregister when subdev flags identify an I2C-backed subdev.

## Integration points
Legacy bridge drivers use these helpers to instantiate tuners, decoders, and sensors on known or scanned I2C addresses. Firmware-described devices are protected from explicit unregister because their lifecycle is owned by firmware/device-core probing rather than the bridge helper.

## Risks
The helper assumes the bound I2C driver set client data to a valid `struct v4l2_subdev`; drivers that do not call `v4l2_i2c_subdev_init()` will fail registration or misbehave. Explicit module loading avoids delayed-probe races but still depends on the requested module name matching `info->type`. Unregister must not remove firmware-created clients; the fwnode check enforces that boundary.

## Test/build signals
Build signals include I2C and V4L2 core availability. Runtime tests should include fixed-address creation, scanned-address creation, missing driver/module, driver without subdev data, registration failure cleanup, firmware-described client unregister avoidance, and tuner address list selection.
