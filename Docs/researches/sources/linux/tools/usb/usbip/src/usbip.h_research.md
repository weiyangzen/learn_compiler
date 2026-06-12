# Research: sources/linux/tools/usb/usbip/src/usbip.h

## Purpose

`usbip.h` declares the usbip client subcommand handlers and usage functions.

## Important APIs/Data Structures

It exposes `usbip_attach()`, `usbip_detach()`, `usbip_list()`, `usbip_bind()`, `usbip_unbind()`, `usbip_port_show()`, and usage helpers.

## Control Flow

`usbip.c` includes the header and binds these functions into its command table.

## Dependencies

It is standalone aside from the C compiler's function declaration support.

## Integration Points

This header is the local interface between the dispatcher and per-command source files.

## Risks

Prototype drift would break command dispatch builds. The header does not describe ownership or parsing rules, so handlers keep those details.

## Test/Build Signals

Successful compilation of `usbip.c` against all command implementations validates it.
