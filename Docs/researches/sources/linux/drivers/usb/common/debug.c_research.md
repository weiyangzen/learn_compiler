# Research: sources/linux/drivers/usb/common/debug.c

## Purpose
This file decodes USB control requests into readable strings for tracing and debug output.

## Important APIs and Data Structures
The exported API is `usb_decode_ctrl()`. Internal helpers decode standard requests such as GET_STATUS, SET/CLEAR_FEATURE, SET_ADDRESS, GET/SET_DESCRIPTOR, GET/SET_CONFIGURATION, GET/SET_INTERFACE, SYNCH_FRAME, SET_SEL, and SET_ISOCH_DELAY. It uses descriptor type, recipient, direction, feature, and test-mode constants from USB ch9 headers.

## Control Flow
`usb_decode_ctrl()` receives setup-packet fields, dispatches standard requests to specialized decoders when possible, and falls back to a generic formatter for unknown or class/vendor requests. Each helper writes a bounded human-readable description into the caller-provided buffer.

## Dependencies
The file depends on USB ch9 constants and kernel string formatting. It is compiled into `usb-common` only when `CONFIG_TRACING` is enabled by the local Makefile.

## Integration Points
Tracing code and USB debug paths can call `usb_decode_ctrl()` to turn raw setup packets into readable event text. The exported symbol sits in the common USB module, so host and gadget tracing can share one decoder.

## Risks
The decoder is diagnostic rather than authoritative; it formats fields but does not validate every request combination. Unknown descriptor, feature, or recipient values must remain safely printable. Because it is conditional on tracing, code that expects the symbol in non-tracing builds would fail to link.

## Test and Build Signals
Build signals are `debug.o` being linked only for tracing builds and `usb_decode_ctrl` resolving for trace users. Runtime signals include meaningful trace strings for standard control transfers and safe generic output for vendor/class requests.
