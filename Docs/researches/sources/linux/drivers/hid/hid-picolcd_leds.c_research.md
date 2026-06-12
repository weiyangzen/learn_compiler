# Research: sources/linux/drivers/hid/hid-picolcd_leds.c

## Purpose

This file exposes PicoLCD general-purpose outputs as eight Linux LED class devices. It maintains an 8-bit LED state and sends it to the device using `REPORT_LED_STATE`.

## Important APIs and Data Structures

The public functions are `picolcd_init_leds()`, `picolcd_exit_leds()`, and `picolcd_leds_set()`. Each LED is represented by a dynamically allocated `struct led_classdev` with an adjacent name buffer. The shared state is `data->led[8]` and `data->led_state` in `struct picolcd_data`.

## Control Flow

Initialization validates a one-byte LED report and registers eight LED devices named `<dev>::GPO0` through `<dev>::GPO7`, with max brightness 1 and get/set callbacks. A brightness set locates which LED classdev was called, updates the corresponding bit in `data->led_state`, and calls `picolcd_leds_set()` only when the bit changes. `picolcd_leds_set()` writes the whole byte to the HID report under `data->lock`, unless the device is failed. Exit unregisters and frees all allocated LEDs.

## Dependencies

The file depends on HID core, LED class support, input/debugfs-related headers included for the PicoLCD module family, and the shared PicoLCD header. It uses `picolcd_out_report()` for report lookup.

## Integration Points

`hid-picolcd_core.c` calls LED initialization during LCD-mode probe, calls `picolcd_leds_set()` after reset, and exits LEDs during remove or probe failure. The LEDs are visible through the standard Linux LED class.

## Risks

LED update is whole-byte, so concurrent changes must preserve `data->led_state` coherently. The set callback walks the array by pointer identity; invalid or stale classdev pointers would fail silently after the loop. Error unwinding must unregister only LEDs that were successfully registered.

## Test and Build Signals

Build requires `CONFIG_HID_PICOLCD_LEDS` and LED class support. Runtime validation includes eight LED devices appearing, each brightness write changing the corresponding bit, reset restoring the cached LED state, and remove/unwind freeing all classdev allocations.
