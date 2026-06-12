# Research: sources/linux/drivers/hid/hid-led.c

## Purpose
This file is a simple USB HID RGB LED driver for several notification-light products. It registers Linux LED class devices for RGB channels and translates brightness changes into product-specific HID feature or output reports.

## Important APIs/Data Structures
- `enum hidled_report_type` selects `RAW_REQUEST` feature-report I/O versus `OUTPUT_REPORT`.
- `enum hidled_type` identifies Riso Kagaku, Dream Cheeky, ThingM blink(1), Delcom, and Luxafor devices.
- `struct hidled_config` describes each product: display names, max brightness, LED count, report size/type, optional init callback, and write callback.
- `struct hidled_device`, `struct hidled_rgb`, and `struct hidled_led` hold per-device state, RGB groups, and LED class devices.
- `hidled_send()` serializes outgoing HID writes through `ldev->lock` and a reusable DMA-safe buffer.
- `hidled_recv()` performs feature SET_REPORT followed by GET_REPORT for devices needing initialization/probing.
- Product-specific handlers include `riso_kagaku_write()`, `dream_cheeky_write()`, `thingm_write()`, `delcom_write()`, and `luxafor_write()`.
- `hidled_configs[]` and `hidled_table[]` connect device IDs to behavior through `id->driver_data`.

## Control Flow
`hidled_probe()` allocates device state and a reusable report buffer, parses the HID descriptor, chooses the matching configuration from `hidled_configs[]`, runs any product init, allocates RGB group state, and starts HID hardware with `HID_CONNECT_HIDRAW`. It then reads the hidraw minor number to build LED names and registers red, green, and blue `led_classdev` instances for each RGB group.

LED writes enter the product-specific `brightness_set_blocking` function. Each writer reads current RGB channel brightness from the sibling LED class devices, builds the device-specific report payload, and calls `hidled_send()`. ThingM initialization may downgrade the config to `hidled_config_thingm_v1` after reading firmware version. Delcom initialization reads firmware data and accepts only family code 2.

## Dependencies
- HID core parse/start/raw-request/output-report APIs from `<linux/hid.h>`.
- HID raw support from `<linux/hidraw.h>` for minor-number based LED naming.
- LED subsystem APIs from `<linux/leds.h>`.
- Mutex serialization from `<linux/mutex.h>`.
- Device IDs from `hid-ids.h`.

## Integration Points
- Linux LED class userspace controls color through per-channel LED devices such as `thingmN:red` or `luxaforN:blue:ledM`.
- HID feature reports and output reports communicate directly with each product's firmware.
- The module parameter `riso_kagaku_switch_green_blue` adjusts color-channel interpretation for Riso Kagaku devices.
- HID raw connection remains enabled because the driver starts with `HID_CONNECT_HIDRAW`.

## Risks
- `hidled_send()` requires the device to return exactly the configured report size; devices that return a valid short count will be treated as `-EMSGSIZE`.
- Product protocols are hard-coded byte layouts with sparse comments; firmware variants can break initialization or color writes.
- LED class registration happens after `hid_hw_start()`. If registration fails mid-way, the driver stops hardware, but already devm-registered resources depend on devres cleanup.
- The driver reads `hdev->hidraw` after `HID_CONNECT_HIDRAW`; if hidraw setup behavior changes, LED naming can fail.
- Multiple per-channel writes each send full RGB state, so ordering and cached LED brightness in the LED core determine the final color.

## Test/Build Signals
- Build success requires HID raw and LED subsystem APIs plus all referenced device IDs.
- Probe success logs `"<device name> initialized"` after all LED class devices register.
- Runtime tests should write brightness to red, green, and blue channels and inspect HID reports or visible device color.
- Product-specific tests should cover ThingM v1 firmware detection, Delcom family-code rejection, Dream Cheeky initialization, Luxafor multi-LED addressing, and Riso green/blue swapping.
