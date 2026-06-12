# Research: sources/linux/drivers/media/usb/em28xx/em28xx-i2c.c

## Purpose

This file implements em28xx bridge-backed I2C adapters. It translates Linux `i2c_adapter` transfers into the register and USB-control-message protocols used by EM2800, regular EM28xx, and EM25xx secondary-bus hardware, and it also reads EEPROM data and optionally scans detected I2C clients.

## Important APIs/Data Structures

- `em28xx_i2c_xfer()` is the `i2c_algorithm.master_xfer` entry point used by all registered em28xx adapters.
- `em28xx_i2c_register()` and `em28xx_i2c_unregister()` create and remove per-bus Linux I2C adapters stored in `dev->i2c_adap[]`.
- `enum em28xx_i2c_algo_type` from `em28xx.h` selects one of three transfer backends: EM28xx, EM2800, or EM25xx bus B.
- `em28xx_i2c_eeprom()` reads the bridge EEPROM into `dev->eedata` and `dev->eedata_len`; `em28xx_do_i2c_scan()` probes addresses and records `dev->i2c_hash`.
- Static `em28xx_algo`, `em28xx_adap_template`, and `em28xx_client_template` provide the adapter and internal client templates.

## Control Flow

Adapter registration verifies the required low-level bridge accessors in `struct em28xx`, populates `dev->i2c_bus[bus]`, registers the adapter with `i2c_add_adapter()`, creates an internal client, reads bus-0 EEPROM when present, and optionally scans the bus if `i2c_scan` is set.

`em28xx_i2c_xfer()` rejects transfers after disconnect, takes `dev->i2c_bus_lock`, switches the selected hardware bus for EM2874-style secondary I2C, then iterates over each `i2c_msg`. Zero-length messages probe presence, read messages call the selected receive backend, and write messages call the selected send backend with a stop flag only on the final message.

The EM2800 path is limited to one-to-four-byte transfers and polls register `0x05` for completion. The regular EM28xx path supports up to 64-byte transfers using request IDs that distinguish stop and no-stop writes. The EM25xx bus-B path uses its separate register protocol for the secondary bus.

EEPROM reading selects address `0xa0`, probes with a zero-length receive, reads a 256-byte block with 8-bit or 16-bit addressing, validates/prints fields, and records board-identification hashes.

## Dependencies

- Shared device state, register constants, and algorithm type definitions come from `em28xx.h` and `em28xx-reg.h`.
- Linux I2C core APIs include `i2c_add_adapter()`, `i2c_del_adapter()`, `i2c_master_send()`, `i2c_master_recv()`, and `struct i2c_algorithm`.
- Transfer timing uses `jiffies`, `msecs_to_jiffies()`, `time_is_after_jiffies()`, and `usleep_range()`.
- Low-level USB register operations are provided by function pointers in `struct em28xx`.

## Integration Points

- V4L2, DVB, tuner, decoder, and IR code use the adapters created here to bind external chips.
- EEPROM and I2C scan hashes feed board detection for generic USB IDs.
- Secondary-bus switching updates `EM28XX_R06_I2C_CLK` with `EM2874_I2C_SECONDARY_BUS_SELECT`.
- Debugging is controlled by module parameters `i2c_scan` and `i2c_debug`.

## Risks

- The transfer function uses `rt_mutex_trylock()` and returns `-EAGAIN` instead of sleeping, so callers must tolerate transient I2C failure under contention.
- Stop/no-stop semantics matter for combined register-address-plus-read operations; changing message sequencing can break tuner or demodulator probes.
- EM2800 and EM28xx hardware have different length limits and completion codes, so sharing logic between them would be risky.
- EEPROM reads assume known size and bus placement; future boards with different EEPROM layouts could be misidentified.
- Disconnect checks prevent release-time I2C accesses from touching removed hardware; bypassing them risks USB errors during driver teardown.

## Test/Build Signals

- Build signals include successful compilation of the I2C adapter code and users of `em28xx_i2c_register()` declared in `em28xx.h`.
- Runtime registration should show usable I2C adapters named after the USB interface.
- With `i2c_scan=1`, logs should show discovered addresses and `dev->i2c_hash` on the default bus.
- EEPROM-present devices should populate `dev->eedata`; no-EEPROM devices should return `-ENODEV` without failing adapter registration.
- Transfer failures surface as `-ENXIO`, `-ENODEV`, `-ETIMEDOUT`, `-EOPNOTSUPP`, or warning logs from the send/receive backends.
