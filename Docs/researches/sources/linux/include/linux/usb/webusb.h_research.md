# Research: sources/linux/include/linux/usb/webusb.h

## Purpose
Defines WebUSB platform capability and URL descriptor constants for USB devices exposing WebUSB landing pages. It provides descriptor layouts and limits used by gadget and descriptor-building code.

## Important APIs/Data Structures
Important definitions are `WEBUSB_UUID`, `usb_webusb_cap_data`, `WEBUSB_VERSION_1_00`, landing-page flags, `USB_WEBUSB_CAP_DATA_SIZE`, `WEBUSB_GET_URL`, `webusb_url_descriptor`, URL scheme values, and maximum raw URL length.

## Control Flow
Descriptor code publishes the WebUSB BOS platform capability with version and landing-page index. When userspace or a host requests `WEBUSB_GET_URL`, gadget code returns a `webusb_url_descriptor` containing scheme and URL bytes within the descriptor-size limit.

## Dependencies
Includes `uapi/linux/usb/ch9.h` for USB descriptor types and endian helpers. It depends on USB gadget or descriptor code to populate and serve the structures.

## Integration Points
Used by USB gadget functions or composite descriptors that advertise WebUSB support to browsers and other host software.

## Risks
Descriptor lengths are limited by an 8-bit length field, and URL encoding must match scheme semantics. The fixed landing-page index convention must align with descriptor tables. Endian fields in the capability data need proper initialization.

## Test/Build Signals
Build signals are gadget code using WebUSB descriptors. Runtime validation includes BOS descriptor inspection, host WebUSB capability detection, URL request handling, and boundary tests for maximum URL length.
