# Research: sources/linux/drivers/input/touchscreen/ipaq-micro-ts.c

## Purpose

This file implements the iPAQ Atmel micro companion touchscreen subdevice as a platform input driver. It bridges touchscreen messages delivered by the parent `ipaq_micro` MFD device into Linux input events for X, Y, and `BTN_TOUCH`.

## Important APIs/Data Structures

- `struct touchscreen_data` stores the input device and parent `struct ipaq_micro`.
- `micro_ts_receive()` is the callback installed into the parent MFD object; it decodes 4-byte big-endian coordinate packets and zero-length release packets.
- `micro_ts_toggle_receive()` updates `micro->ts` and `micro->ts_data` while holding the parent spinlock.
- `micro_ts_open()` and `micro_ts_close()` enable or disable delivery according to input-device users.
- `micro_ts_probe()` allocates and registers a simple absolute touchscreen input device.

## Control Flow

Probe obtains the parent `ipaq_micro`, allocates `touchscreen_data` and an input device, sets `BTN_TOUCH`, `ABS_X`, and `ABS_Y` ranges to 0..1023, and registers the input device. Opening the input device installs `micro_ts_receive()` into the parent. Closing or suspending clears that callback. On resume, the driver takes the input mutex and reinstalls the callback only if the input device is currently enabled.

## Dependencies

The driver depends on the platform bus, input core, device-managed allocation, endian helpers, power-management helpers, and `<linux/mfd/ipaq-micro.h>`. Runtime touch data is supplied entirely by the parent MFD driver.

## Integration Points

It binds to platform device name `ipaq-micro-ts`. The main integration contract is the parent `ipaq_micro` callback slot, which must call the registered function with the packet length and message bytes. Userspace sees a normal evdev touchscreen with single-touch absolute axes.

## Risks

The callback pointer is shared with the parent MFD path, so locking around callback install/removal is essential. The receive path assumes exactly 4-byte press packets and zero-length release packets; any protocol extension or malformed length is silently ignored. Suspend forcibly disables the callback and relies on resume/open state to restore it.

## Test/Build Signals

Build coverage comes from compiling the platform driver with the iPAQ micro MFD header available. Runtime signals are successful probe logs, evdev capability discovery for `BTN_TOUCH`, `ABS_X`, and `ABS_Y`, coordinate events on 4-byte packets, and release events on zero-length packets. Suspend/resume testing should confirm callbacks are not left installed while suspended.
