# Research: sources/linux/include/linux/input/mt.h

## Purpose
Defines input multitouch slot state, flags, and helpers for type B multitouch reporting.

## Important APIs/Data Structures
`struct input_mt_slot`, `struct input_mt`, `struct input_mt_pos`, slot accessors, slot initialization/destruction, tracking ID allocation, slot selection, axis predicates, slot-state reporting, pointer emulation, frame sync, unused-slot dropping, slot assignment, and key lookup helpers.

Structures: `struct input_mt_slot`, `struct input_mt`, `struct input_mt_pos`.
Representative macros/constants: `TRKID_MAX`, `INPUT_MT_POINTER`, `INPUT_MT_DIRECT`, `INPUT_MT_DROP_UNUSED`, `INPUT_MT_TRACK`, `INPUT_MT_SEMI_MT`, `INPUT_MT_TOTAL_FORCE`.
Representative prototypes/inlines: `return input_mt_get_value(slot, ABS_MT_TRACKING_ID) >= 0;`; `void input_mt_destroy_slots(struct input_dev *dev);`; `input_event(dev, EV_ABS, ABS_MT_SLOT, slot);`; `return axis == ABS_MT_SLOT || input_is_mt_value(axis);`; `input_mt_report_slot_state(dev, 0, false);`; `void input_mt_report_finger_count(struct input_dev *dev, int count);`; `void input_mt_report_pointer_emulation(struct input_dev *dev, bool use_count);`; `void input_mt_drop_unused(struct input_dev *dev);`; `void input_mt_sync_frame(struct input_dev *dev);`; `int input_mt_get_slot_by_key(struct input_dev *dev, int key);`.

## Control Flow
A touchscreen/touchpad driver initializes slots, selects a slot per contact, reports ABS_MT values and state, syncs each frame, and optionally lets the helper track contacts or emulate pointer events.

## Dependencies
- Direct includes: `linux/input.h`.

## Integration Points
Extends the input core for multitouch devices and is consumed by touchscreen helpers and HID/I2C touch drivers.

## Risks
Slot lifecycle and tracking IDs must be consistent across frames. Misusing direct vs pointer flags or forgetting `input_mt_sync_frame()` causes userspace contact tracking errors.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For input headers, useful runtime signals are correct evdev capability bits, key/axis ranges, and suspend/resume or wakeup behavior on affected drivers.
