# Research: sources/linux/tools/usb/usbip/src/usbip_unbind.c

## Purpose

`usbip_unbind.c` implements `usbip unbind`, returning a device from `usbip-host` control to normal probing.

## Important APIs/Data Structures

`usbip_unbind()`, `usbip_unbind_usage()`, and `unbind_device()` are the main functions.

## Control Flow

The command validates the busid exists and is currently driven by `usbip-host`, writes to the usbip-host `unbind` attribute, removes the busid from `match_busid`, and writes to `rebind` to trigger probing.

## Dependencies

It depends on libudev, sysfs write helpers, and `modify_match_busid()`.

## Integration Points

It reverses `usbip bind` and makes the device available for its normal kernel driver.

## Risks

If unbind succeeds but match_busid removal or rebind fails, driver state can be partially changed. The path buffer size argument in the rebind `snprintf` uses the unbind buffer size, which currently matches but is brittle.

## Test/Build Signals

Success prints unbind completion and the device should no longer appear as exported by `usbipd`.
