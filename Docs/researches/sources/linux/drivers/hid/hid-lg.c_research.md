# Research: sources/linux/drivers/hid/hid-lg.c

## Purpose

`hid-lg.c` is the main special HID driver for selected Logitech devices. It applies report descriptor fixups, maps vendor-specific keyboard/remote usages, corrects malformed HID usage behavior, coordinates Logitech force-feedback initialization, handles a Wii wheel wireless setup sequence, and delegates advanced wheel behavior to `hid-lg4ff.c` when enabled.

## Important APIs and Data Structures

- `struct lg_drv_data` from `hid-lg.h` stores per-device quirk flags and optional device-specific properties used by wheel force feedback.
- Quirk flags such as `LG_RDESC`, `LG_BAD_RELATIVE_KEYS`, `LG_DUPLICATE_USAGES`, `LG_WIRELESS`, `LG_NOGET`, `LG_FF*`, and `LG_RDESC_REL_ABS` drive fixups and initialization.
- Fixed descriptor arrays replace known broken wheel descriptors for Driving Force, Driving Force Pro, Formula Vibration, MOMO, Formula GP, and Formula Force GP devices.
- `lg_report_fixup()` patches descriptors or returns replacement descriptors by product ID.
- `lg_input_mapping()` maps Logitech vendor/consumer usages for remotes and wireless keyboards.
- `lg_input_mapped()` clears bad relative flags, duplicate usage bits, and marks wheel ABS axes as multi-axis to avoid default fuzz/flat handling.
- `lg_probe()` owns HID parse/start and force-feedback module dispatch.

## Control Flow

Probe accepts only USB HID devices, ignores nonzero interfaces for the G29 wheel, allocates `lg_drv_data`, applies `HID_QUIRK_NOGET` when requested, parses HID, clears `HID_CONNECT_FF` for devices with custom FF, and starts HID. For the Wii wheel it sends feature reports to set up the wireless link and random address. Probe then calls exactly one FF initializer based on the quirk set: `lgff_init()`, `lg2ff_init()`, `lg3ff_init()`, or `lg4ff_init()`.

During descriptor parsing, `lg_report_fixup()` runs before input mapping. During input setup, vendor usages are remapped or suppressed based on quirks. Runtime events invert horizontal wheel movement for devices with `LG_INVERT_HWHEEL` and delegate FF4 wheel input adjustment/raw packet rewriting to `lg4ff_adjust_input_event()` and `lg4ff_raw_event()`. Remove calls `lg4ff_deinit()` for FF4 devices, stops HID, and frees driver data.

## Dependencies

This file depends on HID core, USB HID helpers, input mapping APIs, random bytes/wait queues for the Wii wheel setup, `hid-ids.h`, `hid-lg.h`, and `hid-lg4ff.h`. Build-time optional dependencies come through `CONFIG_LOGITECH_FF`, `CONFIG_LOGIRUMBLEPAD2_FF`, `CONFIG_LOGIG940_FF`, and `CONFIG_LOGIWHEELS_FF`.

## Integration Points

The device table binds many Logitech receivers, keyboards, gamepads, wheels, 3D controllers, and SpaceNavigator-style devices. The file is built as `hid-logitech` and uses helper objects listed conditionally in the HID Makefile. It exports the `lg4ff_no_autoswitch` module parameter when wheel FF support is enabled, which controls automatic multimode wheel switching in `hid-lg4ff.c`.

## Risks

Descriptor replacements and byte-offset patches are product/size sensitive and can fail on firmware revisions. The probe path returns failure if optional FF initialization fails, so a device flagged for FF can fail to bind even if generic input would otherwise work. The G29 interface filter is necessary but depends on USB interface numbering. Wii wheel setup sends magic feature reports and waits, so timing or control-transfer failures can affect binding. Quirk flags must remain synchronized with `lg_devices[]`; a wrong flag can change descriptor parsing, input mapping, or force-feedback behavior.

## Test and Build Signals

Build coverage is selected by `CONFIG_HID_LOGITECH`, with optional objects from Logitech FF configs. Test signals include successful descriptor fixup messages for known wheels, no parse/start failures, correct vendor key mappings for Logitech receivers/keyboards, no duplicate relative-key behavior, correct FF initializer log messages by product, working `lg4ff_no_autoswitch` module parameter, and clean removal without leaked wheel sysfs/LED state.
