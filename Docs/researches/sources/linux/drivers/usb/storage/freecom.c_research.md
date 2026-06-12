# Research: sources/linux/drivers/usb/storage/freecom.c

## Purpose
This file implements the `ums-freecom` usb-storage subdriver for Freecom USB/IDE adapters. It wraps ATAPI commands and data phases in Freecom-specific 64-byte packets and exposes the device through the usb-storage/SCSI stack.

## Important APIs/Data Structures
Packet formats include `struct freecom_cb_wrap` for ATAPI commands, `struct freecom_xfer_wrap` for input/output data transfer commands, `struct freecom_ide_out`, `struct freecom_ide_in`, and `struct freecom_status`. Status bits such as `ERR_STAT`, `DRQ_STAT`, and `FCM_STATUS_BUSY` determine phase progression and failure handling.

The main helpers are `freecom_readdata()`, `freecom_writedata()`, `freecom_transport()`, `init_freecom()`, and `usb_stor_freecom_reset()`. Debug builds also include `pdump()` for packet hex dumps.

## Control Flow
`freecom_transport()` sends a Freecom ATAPI packet containing the SCSI CDB, reads a short status packet, and loops on busy status by issuing a status command. It then determines the data length, truncating to the SCSI buffer length when needed.

For `DMA_FROM_DEVICE`, it validates that the device indicates data availability, issues an input transfer command, moves data through `usb_stor_bulk_srb()`, and reads final status. For `DMA_TO_DEVICE`, it issues an output transfer command, sends the SCSI buffer, and reads final status. `DMA_NONE` needs only the command/status phase.

`init_freecom()` sends vendor control requests to retrieve an init string, assert reset, wait, clear reset, and wait again. The reset callback is a stub that returns failure.

## Dependencies
The driver depends on usb-storage transport/protocol/scsiglue/debug headers, SCSI command definitions, unusual Freecom device entries, and USB control/bulk transfer helpers.

## Integration Points
`freecom_probe()` installs `freecom_transport`, names it `"Freecom"`, assigns the Freecom reset callback, sets `max_lun` to zero, and completes usb-storage probe. The USB driver uses normal usb-storage disconnect, suspend/resume, and reset hooks.

## Risks
The transport relies on Freecom-specific status semantics and 20-second firmware timeout behavior. The write path has a comment where direction/status validation remains unimplemented. Reset is not actually supported. Packet length and final status checks are strict; short or malformed status packets become transport errors.

## Test/Build Signals
Build signals are `CONFIG_USB_STORAGE_FREECOM` module compilation and debug/non-debug builds for `pdump()`. Runtime checks include initialization control sequence, INQUIRY/REQUEST_SENSE/MODE_SENSE short status lengths, read and write data phases, busy-loop status polling, final status validation, and error propagation when reset is requested.
