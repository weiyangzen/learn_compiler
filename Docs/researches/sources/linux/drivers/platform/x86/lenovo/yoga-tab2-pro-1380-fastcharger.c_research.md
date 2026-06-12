# Research: sources/linux/drivers/platform/x86/lenovo/yoga-tab2-pro-1380-fastcharger.c

## Purpose
This driver implements the Lenovo Yoga Tablet 2 Pro 1380 custom fast-charging handshake, switching a charger from 5V to 12V through UART signaling over USB data-line pins.

## Important APIs/Data Structures
`struct yt2_1380_fc` stores the serdev device context, pinctrl states, GPIOs, extcon, notifier, work item, and fast-charging state. The driver has both a platform driver and a manually attached serdev driver. Constants define controller/device names, extcon name, retry count, and timing delays.

## Control Flow
Module init registers the serdev driver first, then the platform driver. Platform probe registers pinctrl mappings, finds the UART controller, allocates a serdev child, propagates fwnode data, adds the serdev, and manually attaches the driver. Serdev probe gets extcon/pinctrl/GPIO resources, opens UART at 600 baud, registers extcon notifier, and schedules work. The worker retries: select UART mode, require DCP charger, send `"SC"`, wait, switch pins to GPIO-high, wait for fast-charger extcon state, and reset to UART if unsuccessful.

## Dependencies
It depends on serdev, extcon, pinctrl mappings, GPIO descriptors, workqueues, platform devices, and `serdev_helpers.h` for controller lookup.

## Integration Points
The platform alias is `lenovo-yoga-tab2-pro-1380-fastcharger`, normally created by x86 Android tablet platform glue. It observes extcon states from `i2c-lc824206xa` and controls the `serial0-0` serdev child.

## Risks
Correct pin mux order and delays are hardware-critical. The worker intentionally drives USB data lines as GPIO-high after the command; a wrong board binding could be unsafe. Manual serdev attachment maps `-EAGAIN` back to `-EPROBE_DEFER` and must remove the serdev on failure.

## Test/Build Signals
Build signals include serdev, extcon, pinctrl, GPIO, and platform-driver APIs. Runtime tests should verify platform-created serdev binding, DCP detection, `"SC"` UART writes, pinctrl state transitions, fast-charger extcon detection, retry exhaustion, and cleanup on platform remove.
