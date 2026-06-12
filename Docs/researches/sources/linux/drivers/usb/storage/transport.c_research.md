# Research: sources/linux/drivers/usb/storage/transport.c

## Purpose
This file implements the usb-storage transfer and transport engine for Control/Bulk, Control/Bulk/Interrupt, and Bulk-Only devices. It converts USB URB and scatter-gather behavior into usb-storage transfer codes, transport codes, SCSI command results, sense handling, and reset recovery.

## Important APIs/Data Structures
- `usb_stor_msg_common()` is the common blocking URB submit/wait/cancel path and enforces abort/disconnect race rules.
- Control and bulk helpers: `usb_stor_control_msg()`, `usb_stor_ctrl_transfer()`, `usb_stor_bulk_transfer_buf()`, `usb_stor_bulk_transfer_sg()`, and `usb_stor_bulk_srb()`.
- Transport entry points: `usb_stor_CB_transport()` and `usb_stor_Bulk_transport()`.
- Reset entry points: `usb_stor_CB_reset()`, `usb_stor_Bulk_reset()`, and `usb_stor_port_reset()`.
- `last_sector_hacks()` tracks devices with broken last-sector capacity reporting.
- Uses `struct us_data` dynamic flags such as `US_FLIDX_URB_ACTIVE`, `SG_ACTIVE`, `ABORTING`, `DISCONNECTING`, `TIMED_OUT`, and `RESETTING`.
- Uses Bulk-Only wrappers `bulk_cb_wrap` and `bulk_cs_wrap` through `us->iobuf`.

## Control Flow
`usb_stor_invoke_transport()` clears residual state, calls the selected transport callback, checks timeout/abort and transport failure, optionally issues auto-REQUEST_SENSE, handles SANE_SENSE fallback, applies READ(10) retry and underflow checks, and finally maps results for the SCSI midlayer. Low-level transfers pass through `usb_stor_msg_common()` so abort and disconnect code can reliably unlink exactly one active URB. Bulk-Only transport sends a CBW, performs the data phase if needed, reads a CSW with retries for known broken devices, validates tag/status/signature heuristics, updates residue, and returns a transport code.

## Dependencies
- Includes usb-storage internals: `usb.h`, `transport.h`, `protocol.h`, `scsiglue.h`, and `debug.h`.
- Uses USB core APIs for URBs, endpoint halt clearing, scatter-gather requests, and device reset.
- Uses SCSI core APIs for command residuals, sense preparation/restoration, sense normalization, and host locking.
- Includes block and sd headers for last-sector capacity checks.

## Integration Points
- `usb.c` installs these functions into `struct us_data` transport and reset callbacks based on interface protocol.
- Protocol handlers call `usb_stor_invoke_transport()` after preparing command format.
- SCSI error handling invokes `usb_stor_stop_transport()` and reset helpers during abort/reset paths.
- The exported helpers are available to usb-storage subdrivers that need shared transfer primitives.

## Risks
- URB abort races are central: bypassing `usb_stor_msg_common()` for queued SCSI commands can hang or double-cancel I/O.
- Bulk-Only residue, CSW signature learning, and skipped-data-phase handling are compatibility heuristics; changes can regress broken bridge firmware.
- Auto-sense retry and SANE_SENSE toggling affect error reporting and can cause retry storms if mishandled.
- Reset paths intentionally drop `dev_mutex` around port reset; lock ordering changes can deadlock with USB reset callbacks.

## Test/Build Signals
- Build should show exported symbol users resolving under `MODULE_IMPORT_NS` users such as UAS or subdrivers.
- Runtime validation should include normal reads/writes, stalled endpoints, short transfers, aborted commands, disconnect during transfer, GetMaxLUN quirks, Bulk-Only phase errors, and SCSI auto-sense correctness.
