# Research: sources/linux/drivers/usb/storage/initializers.h

## Purpose
This header declares the USB Mass Storage special initializer functions implemented in `initializers.c`. It documents which device classes each initializer targets and makes the functions available to unusual-device table wiring.

## Important APIs/Data Structures
The public API consists of three functions taking `struct us_data *`: `usb_stor_euscsi_init()`, `usb_stor_ucr61s2b_init()`, and `usb_stor_huawei_e220_init()`. The header includes `usb.h` and `transport.h`, which provide the storage core state and transport structures needed by implementations and callers.

## Control Flow
There is no executable control flow in the header. Its comments describe intended effects: eUSCSI bridge multi-target mode, UCR-61S2B four-slot activation, and Huawei E220 multi-port mode.

## Dependencies
The header depends on usb-storage local headers for `struct us_data` and transport-related definitions. It has no include guard in the displayed file, so repeated inclusion safety relies on surrounding include patterns or the included headers' guards.

## Integration Points
The declarations are used by usb-storage unusual-device definitions and the base storage build, which includes `initializers.o` in `usb-storage-y`. The functions provide early setup hooks before normal transport handling.

## Risks
The absence of a local include guard can be fragile if the header grows definitions later. Comments and declarations must stay aligned with `initializers.c`; mismatched signatures would break builds at call sites.

## Test/Build Signals
Build signals are successful compilation of `initializers.c` and any unusual-device table references to these functions. Runtime signals are device-specific mode changes after probe for eUSCSI, UCR-61S2B, and Huawei E220 devices.
