# Research: sources/linux/drivers/video/fbdev/core/fb_ddc.c

## Purpose
This file implements fbdev DDC/EDID reading over an I2C adapter. It probes the standard EDID address and returns a dynamically allocated EDID block to callers.

## Important APIs and Data Structures
The exported API is `fb_ddc_read(struct i2c_adapter *adapter)`. The internal helper `fb_do_probe_ddc_edid()` reads one `EDID_LENGTH` block from I2C address `0x50` using a write of offset zero followed by an I2C read. `fb_ddc_read()` directly manipulates `struct i2c_algo_bit_data` SCL/SDA callbacks around the actual transfer.

## Control Flow
The probe allocates a buffer, attempts the two-message I2C transfer, returns the buffer on success, and frees it on transfer failure. The public function raises SCL, performs up to three old-monitor DDC initialization sequences by toggling SDA/SCL with sleeps, calls the probe, performs a stop/release sequence, and finally leaves both DDC lines high.

## Dependencies
It depends on `CONFIG_FB_DDC`, I2C core, I2C bit-banging adapter data, delay APIs, memory allocation, the EDID block length definition, and the standard DDC EDID slave address.

## Integration Points
Framebuffer drivers call `fb_ddc_read()` during monitor detection to populate mode lists or choose safe defaults. The helper is built as `fb_ddc.o` and exports its symbol GPL-only style for fbdev users.

## Risks
DDC reads can fail because of missing pull-ups, broken adapters, absent monitors, or nonstandard EDID devices. The code assumes the adapter uses `i2c_algo_bit_data`; callers must pass a compatible bit-banged adapter. This helper returns raw EDID bytes and does not validate the header or checksum, so callers must validate before trusting modes.

## Test and Build Signals
Build coverage requires `CONFIG_FB_DDC` and I2C bit-banging support. Runtime signals include successful EDID reads from address `0x50`, graceful `NULL` returns on disconnected displays, no memory leaks on transfer failure, DDC lines released high after attempts, and downstream mode-selection code validating and accepting the returned EDID block.
