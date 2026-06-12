# Research: sources/linux/drivers/media/usb/cx231xx/cx231xx-i2c.c

## Purpose

`cx231xx-i2c.c` exposes the cx231xx hardware I2C masters as Linux `i2c_adapter` instances and bridges Linux I2C messages to cx231xx USB vendor commands. It also implements a two-channel mux on hardware master 1, optional bus scanning, and special handling for Xceive XC5000 tuner transactions that need GPIO-backed I2C workarounds.

## Important APIs and Data Structures

- `cx231xx_i2c_xfer()` is the `i2c_algorithm.master_xfer` implementation used by all cx231xx I2C adapters.
- Transfer helpers are `cx231xx_i2c_send_bytes()`, `cx231xx_i2c_recv_bytes()`, `cx231xx_i2c_recv_bytes_with_saddr()`, and `cx231xx_i2c_check_for_device()`.
- Adapter lifecycle APIs are `cx231xx_i2c_register()` and `cx231xx_i2c_unregister()`.
- Mux lifecycle APIs are `cx231xx_i2c_mux_create()`, `cx231xx_i2c_mux_register()`, `cx231xx_i2c_mux_unregister()`, and `cx231xx_i2c_mux_select()`.
- `cx231xx_get_i2c_adap()` returns a physical or muxed adapter for `I2C_0`, `I2C_1`, `I2C_2`, `I2C_1_MUX_1`, or `I2C_1_MUX_3`.
- Key data structures are `struct cx231xx_i2c`, `struct cx231xx_i2c_xfer_data`, `struct i2c_adapter`, `struct i2c_msg`, and `struct i2c_mux_core`.

## Control Flow

Each Linux I2C transfer is serialized with `dev->i2c_lock`. `cx231xx_i2c_xfer()` iterates message by message: zero-length messages become presence checks, read messages call `cx231xx_i2c_recv_bytes()`, write-then-read pairs to the same address with a one- or two-byte subaddress use `cx231xx_i2c_recv_bytes_with_saddr()`, and all other writes call `cx231xx_i2c_send_bytes()`. Successful completion returns the number of messages processed.

Regular transfers fill `struct cx231xx_i2c_xfer_data` and call `dev->cx231xx_send_usb_command()`. XC5000 tuner transfers are special-cased: certain register writes and reads use `dev->cx231xx_gpio_i2c_write()` or `dev->cx231xx_gpio_i2c_read()` to handle clock stretching, firmware-load status, busy checks, lock status, and post-firmware-load command behavior. Large XC5000 writes are split into 16-byte chunks with `i2c_nostop` and `i2c_reserve` adjusted between chunks.

Adapter registration copies a template adapter, names it with the device name and bus number, stores `algo_data`, associates the V4L2 device as adapter data, and calls `i2c_add_adapter()`. The mux is allocated on hardware bus 1 with two virtual adapters; selecting a mux channel calls `cx231xx_enable_i2c_port_3(dev, chan_id)`.

## Dependencies

The file depends on Linux I2C and I2C mux infrastructure, kernel module parameters, media/V4L2/tuner headers, and `cx231xx.h`. Its actual hardware access is delegated to core callbacks stored in `struct cx231xx`, especially `cx231xx_send_usb_command`, `cx231xx_gpio_i2c_write`, `cx231xx_gpio_i2c_read`, and `cx231xx_enable_i2c_port_3`.

## Integration Points

- `cx231xx-core.c` initializes `dev->i2c_bus[0..2]`, registers them through this file, creates the mux, and runs optional scans through `cx231xx_do_i2c_scan()`.
- DVB and IR setup use `cx231xx_get_i2c_adap()` to locate demod, tuner, and IR client buses.
- Board fields `tuner_i2c_master`, `tuner_addr`, and `tuner_type` decide whether a message is considered an XC5000 tuner access and which real port a muxed bus maps to.
- The mux exposes two views of I2C master 1, with `dev->port_3_switch_enabled` determining whether logical bus 1 is really `I2C_1_MUX_1` or `I2C_1_MUX_3`.

## Risks

- `cx231xx_i2c_recv_bytes()` builds `saddr_dat` as `msg->buf[0] << 8 | msg->buf[1]` even when `msg->len` may be one for the XC5000 path, so callers must avoid one-byte buffers on that path or rely on higher-level message patterns.
- `cx231xx_get_i2c_adap()` uses `BUG()` on invalid ports, making invalid board data a hard kernel failure.
- The XC5000 workarounds depend on mutable `dev->xc_fw_load_done`; incorrect state can route transactions through the wrong I2C mechanism.
- `cx231xx_do_i2c_scan()` assumes the requested adapter exists and suppresses transfer errors only by setting `i2c_scan_running`; scanning can still perturb devices if enabled.
- Mux unregister assumes `dev->muxc` was successfully created.

## Test and Build Signals

- Build signal is successful compilation with `CONFIG_I2C` and I2C mux support.
- Runtime registration should log no `i2c bus N register FAILED` warnings and should create base adapters plus two muxed adapters for bus 1.
- Functional tests should probe tuner, demod, EEPROM, and IR devices through physical and muxed buses, run write/read subaddress transactions, and verify XC5000 firmware load, busy, lock, and analog frequency operations.
- Optional `i2c_scan=1` output can confirm address visibility, but it should be used carefully because it performs live bus reads.
