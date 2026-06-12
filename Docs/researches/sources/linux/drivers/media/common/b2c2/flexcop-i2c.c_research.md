# Research: sources/linux/drivers/media/common/b2c2/flexcop-i2c.c

## Purpose
This file implements the FlexCop internal two-wire bus controller and exposes three Linux I2C adapters for demodulator, EEPROM, and tuner access.

## Important APIs/Data Structures
- `flexcop_i2c_request()` is the exported low-level FlexCop read/write helper.
- `flexcop_i2c_init()` registers three `struct i2c_adapter` instances on `fc->fc_i2c_adap`.
- `flexcop_i2c_exit()` unregisters adapters when initialized.
- `flexcop_master_xfer()` adapts Linux `struct i2c_msg` transfers into FlexCop register transactions.
- `flexcop_i2c_operation()` polls `tw_sm_c_100` until the chip reports completion or an ACK error.

## Control Flow
I2C initialization assigns ports, adapter names, algorithm callbacks, parent device pointers, and adapter-private data before registering all three adapters. A transfer enters `flexcop_master_xfer()`, locks `fc->i2c_mutex`, treats write-plus-read message pairs as register reads, treats single messages as writes, and calls `fc->i2c_request()`. `flexcop_i2c_request()` chunks transfers into at most four bytes, fills `tw_sm_c_100`, uses `tw_sm_c_104` for bytes 2-4 on writes or reads it back on reads, and advances the base register address per chunk.

## Dependencies
- Uses Linux I2C core APIs: `i2c_add_adapter`, `i2c_del_adapter`, `i2c_set_adapdata`, and `struct i2c_algorithm`.
- Uses FlexCop register bitfields `tw_sm_c_100` and `tw_sm_c_104`.
- Depends on `struct flexcop_device` fields and `struct flexcop_i2c_adapter` from the common FlexCop headers.

## Integration Points
Frontend, tuner, and EEPROM code consume these adapters as ordinary Linux I2C buses. `flexcop_device_initialize()` runs I2C setup before MAC EEPROM reads and frontend attachment.

## Risks
- `flexcop_i2c_operation()` busy-polls up to `FC_MAX_I2C_RETRIES` without sleeping.
- Probe-style one-byte reads are faked as successful, which avoids unsupported hardware behavior but can mask absent devices.
- Rev 2.7 SkyStar/CableStar handling changes `no_base_addr_ack_error`; regressions here can break gated tuners.
- Write messages assume at least one byte for the register address before payload.

## Test/Build Signals
- Build signal: adapter registration requires I2C core symbols and FlexCop register definitions.
- Runtime signal: `i2cdetect`-style probes may appear successful for short reads by design.
- Device signal: tuner and demodulator probing must complete after `flexcop_i2c_init()`, and teardown should delete adapters in reverse order.
