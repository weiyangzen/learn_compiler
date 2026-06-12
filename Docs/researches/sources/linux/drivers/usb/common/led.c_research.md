# Research: sources/linux/drivers/usb/common/led.c

## Purpose
This file implements USB activity LED triggers for host and gadget events.

## Important APIs and Data Structures
It defines LED triggers `ledtrig_usb_gadget` and `ledtrig_usb_host`. The exported function `usb_led_activity(enum usb_led_event ev)` maps events to trigger pulses. Init and exit hooks `ledtrig_usb_init()` and `ledtrig_usb_exit()` register and unregister the triggers.

## Control Flow
Common USB initialization calls `ledtrig_usb_init()`, which registers the gadget and host LED triggers. Runtime callers invoke `usb_led_activity()` with a host or gadget event, and the matching trigger emits `LED_FULL` as a one-shot activity signal. Module exit unregisters the triggers.

## Dependencies
The file depends on the LED trigger framework and USB LED event enum declarations from USB headers. It is only built into `usb-common` when `CONFIG_USB_LED_TRIG` is enabled.

## Integration Points
Host and gadget code can use `usb_led_activity()` to surface traffic/activity through configured LED class devices. `common.h` lets `common.c` call the lifecycle hooks without conditional code.

## Risks
The triggers are global and coarse-grained, so they signal activity but not per-port or per-device state. Calling `usb_led_activity()` before trigger registration or after exit must remain harmless through LED trigger framework behavior. Misconfigured LED triggers can make runtime behavior appear absent even when code executes.

## Test and Build Signals
Build signals include successful compilation with LEDS_CLASS and LEDS_TRIGGERS enabled. Runtime signals are visible `usb-gadget` and `usb-host` LED trigger choices and activity pulses when host or gadget events are reported.
