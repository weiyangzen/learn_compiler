# Research: sources/linux/drivers/hid/hid-lenovo.c

## Purpose

`hid-lenovo.c` is the special HID driver for IBM/Lenovo keyboards, TrackPoint keyboards, ScrollPoint mice, tablet keyboards, and one I2C Yoga keyboard descriptor quirk. It corrects broken report descriptors, maps Lenovo vendor usages to Linux input keys, exposes TrackPoint and Fn-lock tuning through sysfs, registers audio mute LEDs, handles raw hotkey reports, and restores device-specific modes after resume.

## Important APIs and Data Structures

- `struct lenovo_drvdata` is the per-device state container. It stores LED report bytes, LED state, LED class devices, a mutex for shared LED output reports, Fn-lock work, TrackPoint settings, Compact keyboard middle-button workaround state, and the associated `hid_device`.
- `lenovo_report_fixup()` patches report descriptors for the ThinkPad Pro Dock, TrackPoint Keyboard II Bluetooth mode, and Yoga Slim 7x keyboard.
- `lenovo_input_mapping*()` variants translate product-specific vendor usages into `KEY_*`, `BTN_MIDDLE`, `REL_WHEEL`, and `REL_HWHEEL` mappings.
- `lenovo_raw_event()` rewrites malformed Compact USB keyboard Fn-F12 reports and converts ThinkPad X12 tablet raw report ID `0x03` hotkeys into normal input key events.
- Sysfs attributes include TrackPoint controls (`press_to_select`, `dragging`, `release_to_select`, `select_right`, `sensitivity`, `press_speed`) and keyboard controls (`fn_lock`, Compact keyboard `sensitivity`, `middleclick_workaround`).
- `lenovo_register_leds()` registers `audio-mute` and `audio-micmute` LED class devices with hardware-specific setters.

## Control Flow

Driver registration uses `module_hid_driver(lenovo_driver)`. Probe first calls `hid_parse()` and `hid_hw_start()`, then dispatches by product ID. `lenovo_probe_tpkbd()` only proceeds on the TrackPoint subdevice marked earlier by `lenovo_input_mapping_tpkbd()`, validates required feature/output reports, creates the TrackPoint sysfs group, initializes defaults, registers LEDs, and sends feature settings. `lenovo_probe_cptkbd()` ignores the keyboard half for USB devices, creates driver state on the USB mouse or Bluetooth device, initializes Fn-lock/sensitivity/middle-click state, sends keyboard feature commands, and creates its sysfs group. `lenovo_probe_tp10ubkbd()` searches output reports for the Lenovo LED/Fn-lock application, initializes output-report locking and deferred Fn-lock sync work, sets the initial Fn-lock state, creates sysfs, and registers LEDs.

Input setup runs through `input_mapping`, `input_configured`, `raw_event`, and `event` callbacks. Mapping functions decide which vendor usages become Linux input events and which compatibility reports to suppress. The event path updates cached Fn-lock state and, for Compact keyboards, optionally suppresses raw middle-button events until release to distinguish scroll gestures from middle click. Remove dispatches to matching cleanup helpers, unregisters sysfs/LEDs, cancels work for TP10/X1/X12-style keyboards, and stops HID hardware.

## Dependencies

This file depends on the HID core, input subsystem, LED subsystem, sysfs/device APIs, mutex/workqueue support, and `hid-ids.h` product IDs. It uses HID helpers such as `hid_parse()`, `hid_hw_start()`, `hid_hw_raw_request()`, `hid_hw_output_report()`, `hid_hw_request()`, `hid_validate_values()`, `hid_map_usage_clear()`, and `hid_set_drvdata()`.

## Integration Points

The module binds through `lenovo_devices[]` to Lenovo/IBM USB, Bluetooth, and I2C HID IDs. It integrates with userspace through standard input events, LED class triggers (`audio-mute`, `audio-micmute`), and sysfs attributes on the HID device. X1/X12 tablet keyboard entries deliberately bind to `HID_GROUP_GENERIC` so other drivers can own touchpad/TrackPoint functions. Resume support calls `lenovo_features_set_cptkbd()` for USB Compact/TrackPoint II mouse interfaces to reapply feature state.

## Risks

Descriptor fixups use exact offsets and sizes, so firmware revisions can silently bypass intended corrections or corrupt unexpected descriptors if matching is too loose. Several hardware commands assume report IDs and report field layouts validated only for known devices. Fn-lock state is partly cached because some devices cannot be read back, so failed output reports can leave software and hardware out of sync. The Compact keyboard middle-click workaround intentionally intercepts `BTN_MIDDLE`; regressions here can drop middle clicks or scroll events. Raw hotkey conversion emits synthetic press/release events on the first input device found, which depends on input list availability.

## Test and Build Signals

Build coverage is controlled by `CONFIG_HID_LENOVO` via `drivers/hid/Makefile`. Useful test signals are successful module build, driver binding to listed IDs, clean `hid_parse()` and `hid_hw_start()` logs, creation of the expected sysfs groups only on the intended interfaces, visible mute/micmute LEDs, correct Fn hotkey events from `evtest`, TrackPoint sysfs writes taking effect, and suspend/resume preserving Compact keyboard native middle-button and sensitivity behavior.
