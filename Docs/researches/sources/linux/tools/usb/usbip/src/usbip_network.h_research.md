# Research: sources/linux/tools/usb/usbip/src/usbip_network.h

## Purpose

`usbip_network.h` defines the user-space USB/IP operation protocol structures, opcodes, pack macros, and network helper declarations.

## Important APIs/Data Structures

Important structures are `struct op_common`, import/export/unexport/crypkey/devlist requests and replies, and `struct op_devlist_reply_extra`. Key constants are `OP_REQ_IMPORT`, `OP_REP_IMPORT`, `OP_REQ_DEVLIST`, and `OP_REP_DEVLIST`.

## Control Flow

Callers send an `op_common` header, then command-specific packed payloads. Pack macros convert multi-byte fields before send or after receive.

## Dependencies

It depends on config when available, sys/types, stdint, and shared `usbip_usb_device`/`usbip_usb_interface` layouts from `usbip_common.h`.

## Integration Points

`usbip_attach.c`, `usbip_list.c`, and `usbipd.c` use these definitions to interoperate.

## Risks

The protocol layout is packed and versioned by `USBIP_VERSION`; changing fields or pack behavior can break peer compatibility. Some defined operations are marked unused.

## Test/Build Signals

Interop between `usbip` and `usbipd`, especially import and devlist operations, validates this header.
