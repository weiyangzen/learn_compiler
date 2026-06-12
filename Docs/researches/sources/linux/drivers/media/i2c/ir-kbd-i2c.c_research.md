# Research: sources/linux/drivers/media/i2c/ir-kbd-i2c.c

## Purpose
This file implements the `ir-kbd-i2c` I2C driver for infrared receivers, and for Hauppauge/Zilog variants also an IR transmitter. It bridges vendor-specific I2C IR chips to the Linux rc-core input subsystem by polling receiver state, decoding scancodes/protocols, and optionally formatting/transmitting raw IR pulse/space buffers through a Zilog blaster.

## Important APIs and Data Structures
- `struct IR_i2c` is the driver-private object supplied by `media/i2c/ir-kbd-i2c.h`; this file fills its I2C clients, `rc_dev`, polling interval, key decoder callback, transmit client, and lock.
- Receiver callbacks include `get_key_haup_common()`, `get_key_haup()`, `get_key_haup_xvr()`, `get_key_pixelview()`, `get_key_fusionhdtv()`, `get_key_knc1()`, `get_key_geniatech()`, and `get_key_avermedia_cardbus()`.
- `struct code_block` is the packed Zilog transmit payload. It stores limited pulse/space slots, carrier timing fields, encoded code bytes, and checksum bytes.
- rc-core APIs used include `rc_allocate_device()`, `rc_register_device()`, `rc_keydown()`, `rc_unregister_device()`, `rc_free_device()`, and transmit hooks `tx_ir`, `s_tx_carrier`, and `s_tx_duty_cycle`.
- I2C APIs include `i2c_master_recv()`, `i2c_master_send()`, `i2c_transfer()`, and `i2c_new_dummy_device()` for the optional transmitter address.

## Control Flow
- `ir_probe()` allocates `struct IR_i2c`, selects a receiver decoder based on I2C address or platform data, allocates/configures an `rc_dev`, initializes a delayed work poller, optionally initializes the Zilog transmitter at address `0x70`, and registers the rc device.
- `ir_open()` starts delayed polling. `ir_work()` tries to take `ir->lock`, calls `ir_key_poll()`, and reschedules itself by `polling_interval`. If polling reports `-ENODEV`, it unregisters and frees the rc device.
- `ir_key_poll()` invokes the selected `get_key` callback. Positive return values are reported with `rc_keydown()`, zero means no key, negative values are logged.
- Hauppauge receive paths decode RC5 or RC6/MCE-like packets. Other receivers use vendor-specific byte or register layouts and report `RC_PROTO_OTHER`, `RC_PROTO_UNKNOWN`, or RC5 depending on hardware.
- Zilog transmit starts with `zilog_ir_format()`, which quantizes raw pulse/space durations into the hardware’s small set of pulse and space slots, detects trailing repeats, and fills a `code_block`. `zilog_tx()` serializes block upload, send command, readiness polling, and final status validation under `ir->lock`.

## Dependencies
- Kernel rc-core, workqueue, mutex, I2C, delay, unaligned access, and module parameter facilities.
- Header `media/i2c/ir-kbd-i2c.h` for platform data and `struct IR_i2c`.
- rc keymaps such as `RC_MAP_HAUPPAUGE`, `RC_MAP_FUSIONHDTV_MCE`, and AVerMedia maps.

## Integration Points
- Registers as an I2C driver with IDs `ir_video`, `ir_z8f0811_haup`, and `ir_z8f0811_hdpvr`.
- Bridge drivers can override name, keymap, rc protocol mask, polling interval, rc device, and key decoder through platform data.
- The module parameter `enable_hdpvr` gates HDPVR IR support because the file documents known recording problems.
- The optional transmitter integrates through rc-core transmit callbacks rather than exposing a separate device.

## Risks
- Device selection by I2C address is brittle; unsupported or misdescribed hardware fails late with `-ENODEV`.
- The Zilog hardware can encode only a small number of distinct pulse/space lengths; arbitrary captured IR may fail with `-EINVAL`.
- Receiver polling and transmitter upload share one mutex. Polling is skipped while transmit holds the lock, which is intended but can delay receive events.
- Some error paths call `i2c_unregister_device(ir->tx_c)` even when no valid dummy client exists; correctness depends on the initialized `IR_i2c` state expected by the header and kernel helper tolerance.
- Several decoder paths trust hardware packet layouts and return generic protocols, so userspace keymaps must match exact scancode behavior.

## Test and Build Signals
- Build coverage comes from compiling the media I2C driver with rc-core and the `media/i2c/ir-kbd-i2c.h` header available.
- Runtime validation requires I2C receiver hardware for each supported address/key protocol and, for transmit, Zilog/Hauppauge blaster firmware that returns the expected status bytes.
- Useful runtime signals are rc-core key events, `dev_dbg()` packet traces, Zilog firmware version logging, and error logs from failed I2C send/receive or invalid transmit formatting.
