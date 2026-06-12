# Research: sources/linux/drivers/usb/storage/protocol.h

## Purpose
`protocol.h` declares the common usb-storage protocol handlers and scatter-gather transfer-buffer helper APIs implemented in `protocol.c`. It is the local contract used by usb-storage core code and subdrivers.

## Important APIs/Data Structures
- Declares protocol handlers: `usb_stor_pad12_command()`, `usb_stor_ufi_command()`, and `usb_stor_transparent_scsi_command()`.
- Defines `enum xfer_buf_dir` with `TO_XFER_BUF` and `FROM_XFER_BUF`.
- Declares `usb_stor_access_xfer_buf()` for cursor-based scatter-gather copying.
- Declares `usb_stor_set_xfer_buf()` for copying a complete linear response into a SCSI command buffer.

## Control Flow
- The header has no executable flow.
- It defines the direction enum that controls whether `usb_stor_access_xfer_buf()` copies into or out of the SCSI transfer buffer.

## Dependencies
- Function prototypes depend on `struct scsi_cmnd`, `struct us_data`, and `struct scatterlist` being declared by included usb-storage/SCSI headers in consuming files.
- It is paired with `protocol.c` and referenced by many subdrivers that synthesize SCSI responses.

## Integration Points
- Provides the protocol-handler signatures assigned to `us->proto_handler`.
- Provides transfer helper signatures used by device-specific transports like ISD200, Jumpshot, SDDR, and USBAT-style drivers.
- Keeps protocol formatting separate from transport implementations.

## Risks
- Include ordering matters because this header does not itself include all type definitions for the referenced structs.
- Direction enum misuse by callers is not type-safe beyond the enum value.
- Signature drift from `protocol.c` would affect many usb-storage subdrivers.

## Test/Build Signals
- Successful compilation of `protocol.c` and subdrivers validates declarations and exported symbols.
- Linkage confirms exported functions are available to modules that import the usb-storage namespace.
