# Research: sources/linux/drivers/usb/storage/transport.h

## Purpose
This header defines the usb-storage transport interface shared between the core driver, protocol handlers, and subdrivers. It standardizes low-level transfer result codes, transport-level result codes, reset entry points, and helper APIs for control, bulk, and scatter-gather transfers.

## Important APIs/Data Structures
- Transfer result constants: `USB_STOR_XFER_GOOD`, `USB_STOR_XFER_SHORT`, `USB_STOR_XFER_STALLED`, `USB_STOR_XFER_LONG`, and `USB_STOR_XFER_ERROR`.
- Transport result constants: `USB_STOR_TRANSPORT_GOOD`, `FAILED`, `NO_SENSE`, and `ERROR` variants.
- CBI command request `US_CBI_ADSC`.
- Public transport APIs: `usb_stor_CB_transport()`, `usb_stor_Bulk_transport()`, `usb_stor_invoke_transport()`, `usb_stor_stop_transport()`, and reset helpers.
- Public transfer helpers: `usb_stor_control_msg()`, `usb_stor_ctrl_transfer()`, `usb_stor_bulk_transfer_buf()`, `usb_stor_bulk_transfer_sg()`, and `usb_stor_bulk_srb()`.

## Control Flow
The header has no runtime logic, but it defines the contracts used by `transport.c`: protocol code invokes transport helpers; transport helpers return normalized status codes; `usb_stor_invoke_transport()` maps transport outcomes into SCSI command completion semantics.

## Dependencies
- Includes `<linux/blkdev.h>` and relies on declarations of `struct us_data` and `struct scsi_cmnd` from surrounding usb-storage headers.
- Function declarations bind this header to `transport.c`, `usb.c`, and protocol/subdriver code that uses the exported symbols.

## Integration Points
- `usb.c` selects `usb_stor_CB_transport` or `usb_stor_Bulk_transport` based on interface protocol.
- Protocol handlers call `usb_stor_invoke_transport()` to execute prepared SCSI commands.
- Error handlers call `usb_stor_stop_transport()` and reset helpers to abort in-flight USB I/O.

## Risks
- Changing numeric status values would affect comparisons in transport and protocol code.
- Misusing transfer-status constants as transport-status constants, or vice versa, can produce incorrect SCSI results.
- The API assumes callers respect usb-storage locking and abort rules implemented in `transport.c`.

## Test/Build Signals
- Build signal is successful compilation of `transport.c`, `usb.c`, and protocol users.
- Runtime signals include correct SCSI completion status, successful command aborts, and clean reset behavior under USB disconnect or timeout.
