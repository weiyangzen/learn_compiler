# Research: sources/linux/drivers/usb/gadget/legacy/zero.c

## Purpose

`zero.c` implements Gadget Zero, a development and test composite gadget. It provides a source/sink configuration and a loopback configuration to exercise USB gadget enumeration, endpoint allocation, bulk and optional isochronous transfers, and remote wakeup.

## Important APIs and Data Structures

The wrapper uses `device_desc`, two `usb_configuration` objects, string descriptors, function instances/functions for `SourceSink` and `Loopback`, and `struct usb_zero_options gzero_options`. Module parameters control configuration order, autoresume timing, transfer pattern, buffer length, queue depths, and isochronous endpoint parameters.

## Control Flow

`zero_bind()` allocates string IDs, initializes an autoresume timer, obtains SourceSink and Loopback function instances, copies module options into their option structures, obtains function objects, configures wakeup and optional OTG descriptors, registers the two configurations in the chosen order, adds functions, resets endpoint autoconfig between configurations, and applies descriptor overrides. Suspend schedules remote wakeup when enabled; resume cancels the timer. `zero_unbind()` deletes the timer and releases function references.

## Dependencies

The file depends on USB composite core, timer APIs, `g_zero.h`, and the SourceSink and Loopback function implementations.

## Integration Points

It is normally paired with the Linux host `usbtest` driver. SourceSink forwards vendor-specific control requests `0x5b`/`0x5c` through its configuration setup hook. Remote wakeup uses either function wakeup for SuperSpeed or gadget wakeup for lower speeds.

## Risks

Because this is a test gadget, parameter combinations intentionally stress UDCs. Isochronous maxpacket/mult/burst and queue depths can expose controller limits. Autoresume timing must avoid wakeup when unconfigured or disconnected. Configuration ordering affects hosts that poorly handle configuration changes.

## Test and Build Signals

Build with zero, loopback, and source/sink functions. Runtime signals include two configurations with expected labels, successful `usbtest` execution, loopback data integrity, source/sink patterns, remote wakeup with autoresume, SuperSpeed and high/full-speed enumeration, and clean timer shutdown on unload.
