# Research: sources/linux/drivers/hid/hid-picolcd_debugfs.c

## Purpose

This file adds PicoLCD debugfs support for device reset, EEPROM access, flash access, and human-readable HID report tracing. It is compiled only when debugfs support is enabled and is intended for diagnostics and low-level device maintenance.

## Important APIs and Data Structures

The public entry points are `picolcd_debug_out_report()`, `picolcd_debug_raw_event()`, `picolcd_init_devfs()`, and `picolcd_exit_devfs()`. Debugfs files use `struct file_operations` instances for `reset`, `eeprom`, and `flash`.

EEPROM and flash operations use `picolcd_send_and_wait()` to perform synchronous HID transactions. `_picolcd_flash_setaddr()`, `_picolcd_flash_read()`, `_picolcd_flash_erase64()`, and `_picolcd_flash_write()` share address formatting and chunked memory protocol handling. `dump_buff_as_hex()` and the `error_codes` table support debug log formatting.

## Control Flow

`picolcd_init_devfs()` initializes the flash mutex, conditionally creates `reset`, `eeprom`, and `flash` files under the HID debug directory, and derives the flash address size from the read-memory report. `picolcd_exit_devfs()` removes those dentries and destroys the flash mutex.

Writing `reset` accepts `all` or `fb` and calls `picolcd_reset()` plus optional framebuffer reset. EEPROM reads and writes operate in chunks of up to 20 bytes and verify echoed response data. Flash reads operate in chunks of up to 32 bytes. Flash writes require 64-byte alignment and size multiples, erase each block first, and then write chunks through the LCD or bootloader report ids depending on `PICOLCD_BOOTLOADER`.

Report tracing functions inspect outgoing and incoming report ids, format fields such as brightness, contrast, reset delays, EEPROM addresses, flash addresses, firmware versions, and errors, then send text to HID debug infrastructure.

## Dependencies

The file depends on HID debug support, debugfs, seq_file, fb helpers through `picolcd_fbinfo()`, hex formatting, user-copy helpers, and shared PicoLCD protocol definitions. It also depends on the core transaction helper and reset/framebuffer helpers.

## Integration Points

`hid-picolcd.h` wraps `hid_hw_request()` under `CONFIG_DEBUG_FS` so `picolcd_debug_out_report()` observes outgoing reports before submission. `hid-picolcd_core.c` calls `picolcd_debug_raw_event()` for every raw report and calls init/exit debugfs helpers during probe and remove.

## Risks

The debugfs interface can read and write device EEPROM/flash, so alignment, bounds, and echo checks are important. Flash writes may leave blocks erased or partially written after errors. `picolcd_debug_flash_write()` increments `*off` both inside `_picolcd_flash_write()` and again in the caller, a behavior worth preserving only if confirmed intentional. Debug formatting is best-effort and must avoid expensive work when HID debug listeners are absent.

## Test and Build Signals

Build requires `CONFIG_DEBUG_FS` and PicoLCD support. Runtime validation includes creation of expected debugfs files, successful EEPROM read/write echo checks, flash read bounds behavior, aligned flash write/erase behavior, reset commands, and HID debug output showing decoded report names and fields without breaking normal report submission.
