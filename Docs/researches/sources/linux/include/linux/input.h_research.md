# Research: sources/linux/include/linux/input.h

## Purpose
Defines the central in-kernel input device, handler, handle, value, polling, allocation, registration, event reporting, capability, and timestamp APIs.

## Important APIs/Data Structures
Core types include `struct input_dev`, `struct input_value`, `enum input_clock_type`, input handlers/handles, and poller support. APIs allocate/register/unregister devices, open/close handles, report keys/relative/absolute/switch/MSC/LED/SND/FF events, set capabilities/absolute params, manage keycodes, grabs, inhibition, timestamps, and device-managed registration.

Structures: `struct input_dev_poller`, `struct input_value`, `struct input_dev`, `struct input_handle`, `struct input_handler`, `struct ff_device`.
Enums: `enum input_clock_type`.
Representative macros/constants: `ABS_MT_FIRST`, `ABS_MT_LAST`, `to_input_dev`, `INPUT_DEVICE_ID_MATCH_DEVICE`, `INPUT_DEVICE_ID_MATCH_DEVICE_AND_VERSION`, `INPUT_GENERATE_ABS_ACCESSORS`.
Representative prototypes/inlines: `unsigned long propbit[BITS_TO_LONGS(INPUT_PROP_CNT)];`; `unsigned long evbit[BITS_TO_LONGS(EV_CNT)];`; `unsigned long keybit[BITS_TO_LONGS(KEY_CNT)];`; `unsigned long relbit[BITS_TO_LONGS(REL_CNT)];`; `unsigned long absbit[BITS_TO_LONGS(ABS_CNT)];`; `unsigned long mscbit[BITS_TO_LONGS(MSC_CNT)];`; `unsigned long ledbit[BITS_TO_LONGS(LED_CNT)];`; `unsigned long sndbit[BITS_TO_LONGS(SND_CNT)];`; `unsigned long ffbit[BITS_TO_LONGS(FF_CNT)];`; `unsigned long swbit[BITS_TO_LONGS(SW_CNT)];`.

## Control Flow
A driver allocates an input device, sets identity/capability bitmaps and callbacks, registers it, reports events in frames ending with sync, and input handlers deliver those events to consumers such as evdev.

## Dependencies
- Direct includes: `linux/time.h`, `linux/list.h`, `uapi/linux/input.h`, `linux/device.h`, `linux/fs.h`, `linux/timer.h`, `linux/mod_devicetable.h`.

## Integration Points
Sits above UAPI input event codes and below input handlers, device model, timers, force feedback, multitouch helpers, and module/device ID matching.

## Risks
Event callbacks run under `event_lock` and must not sleep. Capability bitmaps, keycode tables, absolute ranges, and registration lifetimes are ABI-visible and easy to misconfigure.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For input headers, useful runtime signals are correct evdev capability bits, key/axis ranges, and suspend/resume or wakeup behavior on affected drivers.
