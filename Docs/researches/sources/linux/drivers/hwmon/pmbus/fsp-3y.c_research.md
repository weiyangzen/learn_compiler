# Research: sources/linux/drivers/hwmon/pmbus/fsp-3y.c

## Purpose
This PMBus driver supports FSP/3Y-Power YM-2151E and YH-5151E hot-swap power supplies with model-specific page mappings and non-standard VOUT handling.

## Important APIs/Data Structures
- `enum chips` identifies `ym2151e` and `yh5151e`.
- `struct fsp3y_data` embeds `pmbus_driver_info`, selected chip ID, current real page, and a flag for linear11 VOUT.
- `page_log_to_page_real()` maps PMBus logical pages to device-specific real page numbers.
- `set_page()` writes `PMBUS_PAGE` only when needed and waits 20-30 ms for the device page switch timing quirk.
- `fsp3y_read_byte_data()` and `fsp3y_read_word_data()` inject VOUT mode or sanitize reads for tested commands only.

## Control Flow
Probe detects the model via `PMBUS_MFR_MODEL`, warns on ID mismatch, reads the current page, copies the selected info template, and for YH-5151E detects whether VOUT is linear11 by checking for invalid `VOUT_MODE`. Runtime callbacks translate logical pages to real pages, delay after page changes, hide untested commands, and adjust linear11 VOUT values when needed.

## Dependencies
- Uses I2C SMBus block/byte/word operations, PMBus core, delays, and linear PMBus formats.
- Imports the `PMBUS` namespace.

## Integration Points
- Binds through I2C IDs `ym2151e` and `yh5151e`.
- Exposes only tested telemetry for each page and model.
- PMBus core receives logical pages while the driver manages real hardware page numbers.

## Risks
- Page switching has a documented timing issue; reducing the sleep can return values from the wrong page.
- Unsupported commands may return values with unknown encodings, so the allowlist prevents misleading hwmon attributes.
- YH-5151E VOUT format varies by individual hardware, making probe-time detection important.

## Test/Build Signals
- Build with `CONFIG_SENSORS_FSP_3Y`.
- Runtime tests should cover both models, page mapping, delayed page switching, linear11 and linear16 YH-5151E VOUT cases, and rejection of unsupported commands.
