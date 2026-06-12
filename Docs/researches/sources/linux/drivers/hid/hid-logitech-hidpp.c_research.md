# Research: sources/linux/drivers/hid/hid-logitech-hidpp.c

## Purpose

`hid-logitech-hidpp.c` implements HID++ support for Logitech devices exposed directly over USB/Bluetooth or as child devices behind Logitech receivers. It provides synchronous HID++ command transport, feature discovery, battery and wireless status reporting, high-resolution scrolling, special mouse and keyboard report handling, wireless touchpad support, G920/G923 force feedback, device naming and serial initialization, descriptor fixups, and product-specific quirks.

The driver is intentionally broad: it handles HID++ 1.0 RAP register commands and HID++ 2.0 FAP feature commands, then layers device behavior on top through quirk bits and feature detection.

## Important APIs and Data Structures

- `struct fap`, `struct rap`, and `struct hidpp_report` model HID++ 2.0 feature-access protocol, HID++ 1.0 register-access protocol, and report framing for short, long, and very-long reports.
- `struct hidpp_device` is the central per-device state. It stores the `hid_device`, current input device, send mutex, synchronous response buffer, wait queue, report length support, protocol version, work items, quirk and capability bitmasks, battery state, high-resolution scroll counter, wireless feature index, and connection state.
- `struct hidpp_battery` tracks feature indexes, power-supply descriptor, registered `power_supply`, model name, status, capacity, level, voltage, charge type, online state, and unified-battery supported levels.
- `struct hidpp_scroll_counter` converts high-resolution wheel deltas into `REL_WHEEL_HI_RES` plus compatible low-resolution `REL_WHEEL` events while maintaining remainder and direction state.
- Quirk bits such as `HIDPP_QUIRK_CLASS_WTP`, `HIDPP_QUIRK_CLASS_M560`, `HIDPP_QUIRK_CLASS_K400`, `HIDPP_QUIRK_CLASS_G920`, `HIDPP_QUIRK_FORCE_OUTPUT_REPORTS`, `HIDPP_QUIRK_HIDPP_WHEELS`, and `HIDPP_QUIRK_RESET_HI_RES_SCROLL` select device-specific behavior.
- Capability bits such as `HIDPP_CAPABILITY_HIDPP20_BATTERY`, `HIDPP_CAPABILITY_BATTERY_PERCENTAGE`, `HIDPP_CAPABILITY_HIDPP20_HI_RES_WHEEL`, and `HIDPP_CAPABILITY_ADC_MEASUREMENT` record detected optional features.
- Device-specific private structures include `struct wtp_data`, `struct k400_private_data`, `struct hidpp_ff_private_data`, and `struct hidpp_ff_work_data`.
- The module's `hidpp_driver` wires `.probe`, `.remove`, `.report_fixup`, `.raw_event`, `.event`, `.input_configured`, `.input_mapping`, and `.input_mapped`.

## Control Flow

Probe begins in `hidpp_probe()`. The driver allocates `struct hidpp_device`, stores it as HID driver data before parsing so report fixup can use it, parses the descriptor, validates HID++ report lengths with `hidpp_validate_device()`, and falls back to generic HID if no usable HID++ reports exist. It adds 27 MHz mouse or keyboard quirks based on the first input report application, allocates quirk-specific private data for wireless touchpads or K400 keyboards, initializes work items, mutexes, and wait queues, creates a small sysfs group advertising kernel battery handling, and starts HID hardware without connecting input or hidraw.

After initial `hid_hw_start()` and `hid_hw_open()`, probe enables IO long enough to retrieve name and serial. Unifying children use `hidpp_unifying_init()` through pairing-information register reads; direct USB/Bluetooth devices use `hidpp_non_unifying_init()` through HID++ 2.0 DeviceInformation and GetDeviceNameType features. The driver then stops IO, connects normal HID interfaces, restarts IO, schedules and flushes `hidpp_connect_event()`, optionally initializes G920/G923 force feedback, and finally closes the low-level hardware handle while relying on later input open/close or receiver behavior.

Synchronous command transport uses `hidpp_send_message_sync()`. Callers build RAP or FAP messages through `hidpp_send_rap_command_sync()` or `hidpp_send_fap_command_sync()`. The send mutex is locked, `send_receive_buf` is pointed at the expected response, the report is sent with raw request or output report depending on `HIDPP_QUIRK_FORCE_OUTPUT_REPORTS`, and the thread waits up to five seconds. Incoming raw HID++ reports are matched in `hidpp_raw_hidpp_event()` with `hidpp_match_answer()` or `hidpp_match_error()`, copied into the response buffer, and wake the wait queue.

Connection and feature initialization happen in `hidpp_connect_event()`. It pings the root feature for protocol version and marks devices offline on failure. It runs quirk-specific setup for wireless touchpad raw reports, M560 button mode, K400 tap-to-click policy, HID++ 1.0 wheels, extra mouse buttons, and consumer vendor keys. For HID++ 2.0 devices it caches the wireless-device-status feature index, refreshes the device name when delayed initialization is needed, initializes battery support, initializes high-resolution scrolling for non-USB HID++ devices, refreshes battery state, enables high-resolution scrolling when available, and creates delayed input devices for devices that cannot expose input until after HID++ configuration.

Raw events enter `hidpp_raw_event()`. HID++ short, long, and very-long reports are size checked and sent to `hidpp_raw_hidpp_event()`. That function first consumes synchronous command responses, then handles connection events by scheduling work, handles 27 MHz encryption-key-lost warnings, dispatches battery event parsers for all enabled battery capabilities, schedules high-resolution scroll reset when a device comes back online, and dispatches HID++ 1.0 wheel, extra-button, and consumer-key quirk handlers. If generic HID++ processing does not consume the packet, class-specific raw handlers for wireless touchpads or the M560 run.

Input setup flows through `hidpp_input_configured()`, `hidpp_populate_input()`, `hidpp_input_mapping()`, and `hidpp_input_mapped()`. The driver can suppress generic mappings for wireless touchpads and M560 non-mouse collections, map Dinovo vendor usages, add force-feedback axis classification for G920, add custom relative wheel and button bits, and create delayed input devices when `HIDPP_QUIRK_DELAYED_INIT` is set.

Battery initialization in `hidpp_initialize_battery()` tries HID++ 2.0 features in priority order: K750 solar events, BatteryLevelStatus, UnifiedBattery, BatteryVoltage, and ADCMeasurement. HID++ 1.0 falls back from BatteryStatus to BatteryMileage. Detected capabilities determine which `power_supply` properties are exported. Event handlers update cached values and call `power_supply_changed()`.

High-resolution scroll support is detected by `hidpp_initialize_hires_scroll()` and enabled by `hi_res_scroll_enable()`. HID++ 2.0 can use HiResWheel or HiResolutionScrolling features; HID++ 1.0 fast scrolling is quirk based. The generic `.event` hook catches `REL_WHEEL_HI_RES` usages and emits high and low resolution events through `hidpp_scroll_counter_handle_scroll()`.

Device-specific flows include wireless touchpad raw XY parsing (`wtp_*`), M560 remapping of Windows-oriented side and middle button reports, K400 tap-to-click disabling through Touchpad FW Items, HID++ 1.0 consumer-key report synthesis, and G920/G923 force feedback command queuing through a single-thread workqueue.

Removal in `hidpp_remove()` removes the sysfs group, stops HID hardware, cancels connect and high-resolution reset work, and destroys the send mutex. Force-feedback cleanup is delegated to the input FF destroy callback.

## Dependencies

This file depends heavily on HID core (`hid_parse`, `hid_hw_start`, `hid_connect`, `hid_hw_open`, `hid_hw_raw_request`, `hid_hw_output_report`, raw/event/input callbacks), input core (`input_dev`, multitouch slots, relative/key/absolute events, force feedback), power-supply core, USB helpers, workqueues, wait queues, mutexes, atomics, kfifo headers, unaligned access helpers, and Logitech IDs from `hid-ids.h`.

It integrates with `hid-logitech-dj.c` through child devices in `HID_GROUP_LOGITECH_DJ_DEVICE` and `HID_GROUP_LOGITECH_27MHZ_DEVICE`. Those child devices route HID++ traffic through the receiver while this file treats them as HID++ devices.

## Integration Points

The `hidpp_devices` ID table matches receiver child devices through `LDJ_DEVICE()`, 27 MHz children through `L27MHZ_DEVICE()`, many direct Logitech USB devices, and many Logitech Bluetooth products. The catch-all `LDJ_DEVICE(HID_ANY_ID)` and `L27MHZ_DEVICE(HID_ANY_ID)` make this driver the generic HID++ handler for many Logitech receiver children.

User-visible integration includes input devices, hidraw after `hid_connect()`, power-supply devices named `hidpp_battery_N`, wireless USB status updates for supported headsets, G920/G923 `range` sysfs attribute, and the marker sysfs group `builtin_power_supply`.

Feature discovery is protocol-driven: root feature lookups map feature page IDs to runtime feature indexes. Battery, scrolling, touchpad, wireless status, name, serial, and force-feedback code all depend on those feature indexes remaining valid for the active connection.

## Risks

The synchronous command path depends on raw-event matching while `send_mutex` is locked. A wrong report match, missing wakeup, or unexpected report size can stall callers for the timeout path or consume unrelated HID++ events.

Many protocol errors are positive HID++ error codes while transport errors are negative errno values. Callers must preserve that distinction because some protocol errors mean disconnected, unsupported, busy, or retryable state.

Battery reporting is a matrix of HID++ 1.0, HID++ 2.0, solar, voltage, unified, ADC, percentage, and level-only paths. Incorrect capability flags can expose invalid power-supply properties or fail to update online state.

Input behavior is quirk heavy. Wireless touchpads, M560, K400, Dinovo, 27 MHz keyboards, and G920 wheels all override generic HID interpretation. Changes to raw-event return values can either swallow reports that generic HID should see or leak custom reports to generic HID and duplicate events.

High-resolution scrolling has both feature enablement and event conversion state. Incorrect wheel multiplier handling, online reset handling, or low-resolution remainder logic can break user-visible scrolling.

Force feedback queues HID++ commands asynchronously. Queue growth, destroy ordering, effect-slot bookkeeping, and sysfs range updates are all potential lifetime and latency hazards.

The ID table includes broad catch-all entries. A quirk or report-fixup change can affect many existing and future Logitech devices, not only the named products nearby.

## Test and Build Signals

Compile coverage should validate HID callback signatures, power-supply property arrays, input and force-feedback APIs, USB helper availability, and HID++ report structure sizes. Configurations with and without optional HID battery support elsewhere should still build this file.

Runtime validation should cover direct USB, Bluetooth, Unifying child, and 27 MHz child devices. Key signals include successful name and serial initialization, no fallback to generic HID for true HID++ devices, correct hidraw/input exposure after staged connection, battery `power_supply` updates, high-resolution scroll events with compatible low-resolution events, M560 side/middle button behavior, K400 tap-to-click policy, wireless touchpad multitouch slots, G920/G923 force feedback upload/play/erase/range, and reconnect or reset behavior.

Regression testing should include disconnected devices returning resource or unknown-device errors, busy HID++ retries, devices without very-long reports, invalid report lengths, encryption-key-lost events on 27 MHz keyboards, wireless status updates for headsets, and broad catch-all receiver child matches.
