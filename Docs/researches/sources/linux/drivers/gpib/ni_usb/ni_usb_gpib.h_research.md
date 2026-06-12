# Research: sources/linux/drivers/gpib/ni_usb/ni_usb_gpib.h

## Purpose
This header defines the private protocol contract for the NI USB GPIB driver. It supplies supported USB IDs, endpoint numbers, private state structures, status/register message layouts, vendor command IDs, error codes, control requests, monitored status masks, and inline helpers that serialize register and termination blocks for bulk transfers.

## Important APIs/data structures
- `USB_VENDOR_ID_NI` and `USB_DEVICE_ID_*` identify supported NI USB-B, NI USB-HS, NI USB-HS+, Keithley KUSB-488A, and Measurement Computing USB-488 devices.
- `enum ni_usb_device` identifies adapter-side subdevices: TNT4882-like registers plus two undocumented auxiliary device spaces.
- Endpoint enums split USB-B, HS, and HS+ bulk/interrupt endpoint addresses.
- `struct ni_usb_urb_ctx` holds a completion and timeout flag shared by bulk URB helpers.
- `struct ni_usb_priv` stores interface, endpoints, EOS mode, monitored bits, URBs, transfer locks, timer state, product ID, and REN state.
- `struct ni_usb_status_block` and `struct ni_usb_register` describe parsed responses and outbound register writes.
- `enum ni_usb_bulk_ids`, `enum ni_usb_error_codes`, and `enum ni_usb_control_requests` document command IDs, adapter-side errors, and vendor control requests.
- Inline helpers create termination blocks, register-write headers/entries, and register-read headers/entries.

## Control flow
The C implementation uses this header to choose endpoints during attach, build bulk command packets, parse status blocks into GPIB status updates, and map USB adapter error codes to Linux/GPIB behavior. Register operations start with a header, add per-register tuples, are padded by callers to a four-byte boundary, and end with `NIUSB_TERM_ID` via `ni_usb_bulk_termination()`.

## Dependencies
- Linux mutex, semaphore, USB, and timer headers provide core types.
- `gpibP.h` provides GPIB status bits used by `ni_usb_ibsta_monitor_mask`.
- Consumers rely on NEC7210/TNT4882 register numbering because `nec7210_to_tnt4882_offset()` doubles NEC7210 offsets for TNT4882-compatible access.

## Integration points
- Included by `ni_usb_gpib.c` as the central private driver contract.
- USB IDs feed the USB device table; endpoint constants feed product-specific attach branches.
- Bulk ID constants must match parser and serializer logic in the C file.
- `ni_usb_ibsta_monitor_mask` controls interrupt/control request monitoring behavior.

## Risks
- Several protocol pieces are explicitly undocumented or named `UNKNOWN2`/`UNKNOWN3`, so firmware changes are hard to reason about.
- Endpoint constants are hard-coded by product family; incorrect product routing would send URBs to wrong endpoints.
- Inline serializers write into caller-provided buffers without length checks.
- `struct ni_usb_priv` stores one bulk URB pointer and one context, so callers must preserve serialization assumptions.
- `ni_usb_bulk_register_write()` stores `reg.value` into one byte even though the field is `unsigned short`.

## Test/build signals
- Header compile checks come through `ni_usb_gpib.c`.
- Protocol validation is runtime-only through parser logs and status checks.
- Regression coverage should ensure every product ID selects expected endpoints and serialized packet lengths remain aligned with parser expectations.
