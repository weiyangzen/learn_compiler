# Research: sources/linux/drivers/leds/leds-lp55xx-common.c

## Purpose
This file is the shared implementation for LP55xx-family programmable LED chips. It provides common I2C register access, chip reset/detection, device-tree/platform-data parsing, LED and multicolor LED registration, current attributes, firmware loading, program-memory writes, engine state management, master-fader sysfs helpers, and shared probe/remove entry points.

## Important APIs/Data Structures
The exported entry points include `lp55xx_probe()`, `lp55xx_remove()`, `lp55xx_write()`, `lp55xx_read()`, `lp55xx_update_bits()`, `lp55xx_load_engine()`, `lp55xx_run_engine_common()`, `lp55xx_update_program_memory()`, `lp55xx_firmware_loaded_cb()`, `lp55xx_led_brightness()`, `lp55xx_multicolor_brightness()`, `lp55xx_set_led_current()`, and sysfs helper functions for engine, mux, and master-fader attributes. The code operates on `struct lp55xx_chip`, `struct lp55xx_led`, `struct lp55xx_engine`, and chip-specific `struct lp55xx_device_config`.

## Control Flow
`lp55xx_probe()` allocates the chip and LED arrays, gets match data, populates platform data from DT if needed, validates program-memory size, initializes the chip, registers class LEDs, and then creates common and chip-specific sysfs groups. Chip initialization handles optional enable GPIO sequencing, reset, detection by writing and reading the enable register, and a chip-specific post-init callback. Brightness operations write PWM registers under `chip->lock`; multicolor brightness writes each sub-LED channel. Firmware loading is asynchronous: selecting an engine requests firmware named after the I2C client, the completion callback sets LOAD mode and delegates to the chip's firmware callback. Program memory accepts ASCII hex bytes, validates even instruction length, handles page selection, and writes 32-byte pages.

## Dependencies
The code depends on I2C SMBus byte-data operations, Linux LED and multicolor LED class APIs, firmware loading, OF parsing, GPIO descriptors, optional 32 kHz clock lookup, mutex cleanup guards, bitfield helpers, and LP55xx DT bindings/platform data. It is not a standalone module for any one chip; concrete chip drivers supply match data and register maps.

## Integration Points
Chip drivers such as LP5569 and LP8501 call into this file by setting `.probe = lp55xx_probe`, `.remove = lp55xx_remove`, and populating `lp55xx_device_config`. User-space integration is through LED class devices, per-LED `led_current` and `max_current`, engine sysfs files, and firmware names tied to I2C client names. Device-tree child nodes define logical LEDs, RGB grouping, channels, current limits, triggers, clock mode, enable GPIO, charge-pump mode, and LP8501 power selection.

## Risks
The program-memory parser uses `size - 1` in its loop condition, so callers must provide sane nonzero buffer lengths. The common remove path assumes `i2c_get_clientdata()` returns an LED whose `chip` pointer was set during registration; a partially failed probe must only reach remove after successful setup. Engine sysfs operations depend on chip drivers providing valid `run_engine` and firmware callbacks. Multicolor DT parsing assumes RGB child channel counts fit the platform-data color arrays defined outside this file. Manual sysfs group creation requires balanced removal and can expose attributes only after the device has been initialized.

## Test/Build Signals
Useful build signals are successful compilation of all LP55xx chip drivers that include this file's header and resolution of exported GPL symbols. Runtime signals include chip detection logs, registered LED class devices, working `led_current` sysfs bounds checks, firmware load errors for missing firmware, valid engine mode transitions, and correct cleanup of sysfs plus enable GPIO on remove.
