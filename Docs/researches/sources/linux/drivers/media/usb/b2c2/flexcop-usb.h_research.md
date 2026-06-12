# Research: sources/linux/drivers/media/usb/b2c2/flexcop-usb.h

## Purpose
This header defines the USB-specific state, endpoints, request codes, utility functions, wait timings, and V8 memory constants for the B2C2 FlexCop USB backend.

## Important APIs/data structures
`struct flexcop_usb` contains the USB handles, isochronous buffer/URBs, common FlexCop device pointer, temporary packet buffer, control-message buffer, and mutex. Constants define four isochronous URBs with four frames each, control/data pipe macros, USB request codes, I2C function codes, utility function codes, wait timeouts, V8 memory pages, and memory transfer limits.

## Control flow
The header is passive, but its constants drive `flexcop-usb.c` control-message and streaming setup. Pipe macros assume a local variable named `fc_usb`.

## Dependencies
It includes Linux USB types and forward-references `struct flexcop_device` through members used by the implementation.

## Integration points
`flexcop-usb.c` uses this header to translate common FlexCop operations into USB vendor requests and isochronous endpoint transfers.

## Risks
Pipe macros are context-sensitive and can only be used where `fc_usb` is in scope. Transfer size constants are protocol limits; increasing them beyond device firmware support can break control messages. The request/utility enums encode firmware ABI.

## Test/build signals
Build validates macro and enum use in `flexcop-usb.c`. Runtime validation includes successful register reads/writes, I2C requests, V8 memory reads, and stable isochronous TS packet capture.
