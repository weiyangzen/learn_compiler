# Research: sources/linux/tools/usb/usbip/src/usbip_bind.c

## Purpose

`usbip_bind.c` implements `usbip bind`, preparing a local physical USB device for export by binding it to the `usbip-host` driver.

## Important APIs/Data Structures

`usbip_bind()`, `usbip_bind_usage()`, `bind_device()`, `unbind_other()`, and `bind_usbip()` are the main functions; `enum unbind_status` models pre-bind outcomes.

## Control Flow

The command validates the target busid, rejects devices already attached through vhci, unbinds any existing non-hub/non-usbip driver, adds the busid to `match_busid`, and writes the busid to the usbip-host `bind` sysfs attribute.

## Dependencies

It depends on libudev for device/driver lookup, sysfs write helpers, match_busid utilities, and usbip module-name constants.

## Integration Points

This command makes devices visible to the default `host_driver` backend used by `usbipd`.

## Risks

Unbinding an active device can disrupt normal drivers. Hub devices are skipped. If final bind fails, the code attempts to remove the match_busid entry.

## Test/Build Signals

Runtime success prints bind completion and subsequent `usbip list -l`/`usbipd` enumeration should see the device as exportable.
