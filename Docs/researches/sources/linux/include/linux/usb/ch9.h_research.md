# Research: sources/linux/include/linux/usb/ch9.h

## Purpose
This header exposes kernel helper declarations around USB Chapter 9 device model constants and UAPI descriptor definitions.

## Important APIs/Data Structures
It includes UAPI `usb/ch9.h`, defines `enum usb_ssp_rate`, and declares helpers for endpoint type strings, speed strings, maximum speed/rate lookup from firmware/device properties, state strings, endpoint interval decoding, and optional control-request tracing decode.

## Control Flow
Runtime helpers are external. Callers use them to convert descriptor/state values into policy decisions or diagnostics.

## Dependencies
It depends on UAPI Chapter 9 definitions and forward declares `struct device`.

## Integration Points
Host-side usbcore, gadget drivers, tracing, and device-property parsing use these declarations as shared USB specification vocabulary.

## Risks
Packed descriptor layouts live in UAPI; callers must still validate descriptor lengths. Maximum speed/rate helpers depend on platform firmware properties.

## Test/Build Signals
Signals include host and gadget USB builds, tracing builds, interval decode tests, and device tree/ACPI maximum-speed property tests.
