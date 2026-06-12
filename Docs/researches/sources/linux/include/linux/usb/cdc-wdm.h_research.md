# Research: sources/linux/include/linux/usb/cdc-wdm.h

## Purpose
This header declares the CDC WDM subdriver registration helper for USB communication devices that expose management/control channels.

## Important APIs/Data Structures
The main API is `usb_cdc_wdm_register`, which takes a USB interface, endpoint descriptor, buffer size, WWAN port type, and optional power-management callback, returning a `struct usb_driver *`.

## Control Flow
A parent CDC/WWAN driver calls the registration helper after identifying a management endpoint. The helper registers or binds WDM behavior and uses the callback to manage interface power.

## Dependencies
It depends on `linux/wwan.h` and `uapi/linux/usb/cdc-wdm.h`, plus USB interface and endpoint structures from including contexts.

## Integration Points
CDC MBIM, modem, and WWAN drivers integrate WDM character-device behavior through this helper.

## Risks
Buffer size and endpoint choice must match device descriptors. Power-management callbacks must be balanced with interface runtime PM.

## Test/Build Signals
Signals include CDC WDM and WWAN driver builds, device-node creation, management message I/O, and suspend/resume behavior.
