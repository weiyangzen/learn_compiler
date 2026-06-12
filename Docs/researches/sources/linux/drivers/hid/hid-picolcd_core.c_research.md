# Research: sources/linux/drivers/hid/hid-picolcd_core.c

## Purpose

This is the central PicoLCD HID driver. It owns probe/remove, raw HID event dispatch, synchronous command/reply transactions, keypad input, operation-mode sysfs controls, suspend/resume behavior, and initialization of optional PicoLCD feature modules.

## Important APIs and Data Structures

`picolcd_report()` searches parsed HID report lists for a report id and direction. `picolcd_send_and_wait()` fills an output report, stores a `struct picolcd_pending`, submits the report, and waits up to two seconds for a raw input response to complete it. `picolcd_reset()` sends the reset report, checks firmware/bootloader version, and refreshes optional LCD/backlight/framebuffer/LED state.

The file uses `struct picolcd_data` from the header for shared state. It defines the default keypad map `def_keymap`, sysfs attributes `operation_mode` and `operation_mode_delay`, and the `hid_driver` callbacks.

## Control Flow

`picolcd_probe()` allocates `picolcd_data`, initializes locks and defaults, detects bootloader product id, parses HID reports, starts and opens HID hardware, creates sysfs mode attributes, then calls either `picolcd_probe_lcd()` or `picolcd_probe_bootloader()`.

LCD-mode probe initializes keypad input, CIR, LCD contrast, backlight, framebuffer, LEDs, and debugfs files in sequence. On any failure it unwinds already-created subdevices. Bootloader-mode probe only creates debugfs flash access for bootloader memory reports.

Raw reports enter `picolcd_raw_event()`. Key reports update the keypad input device, IR reports are sent to the CIR module, and all other reports complete any pending synchronous command. The debugfs raw-event logger is called after dispatch.

Removal marks the device failed, removes debugfs and sysfs entries, closes/stops HID, completes any pending waiter, unregisters optional subdevices, destroys the mutex, and frees state.

## Dependencies

The file depends on HID core/debug, input, fb/vmalloc headers for feature integration, completions, user access, module infrastructure, and `hid-ids.h`. Its optional calls are resolved by real implementations or no-op stubs in `hid-picolcd.h`.

## Integration Points

This file is the hub for all PicoLCD siblings. It calls `picolcd_init_backlight()`, `picolcd_init_lcd()`, `picolcd_init_framebuffer()`, `picolcd_init_leds()`, `picolcd_init_cir()`, and `picolcd_init_devfs()`. It exports report lookup, reset, and send-and-wait helpers used by debugfs and feature modules.

## Risks

`picolcd_send_and_wait()` returns the allocated pending object even on timeout; callers must inspect `in_report` and free it. The single `data->pending` slot serializes synchronous requests with `data->mutex`, so any new path must avoid nested send-and-wait calls. Raw event size is capped at 64 bytes. Mode switching writes restart delays and depends on the device disappearing/reappearing externally.

## Test and Build Signals

Build signals include successful compilation across feature combinations. Runtime validation includes probe in LCD and bootloader modes, working keypad events, sysfs mode attributes, version detection, reset-resume restoration, and clean removal while any pending command is completed rather than left blocked.
