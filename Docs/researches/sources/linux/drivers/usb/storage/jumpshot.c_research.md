# Research: sources/linux/drivers/usb/storage/jumpshot.c

## Purpose
`jumpshot.c` implements a usb-storage transport for Lexar Jumpshot CompactFlash readers. The hardware is a USB-to-ATA bridge that does not behave like a fully standard mass-storage device, so the driver emulates common SCSI disk responses and sends bridge-specific control/bulk sequences for ATA-style sector access.

## Important APIs/Data Structures
- Device matching is defined by `jumpshot_usb_ids` and `jumpshot_unusual_dev_list`.
- `struct jumpshot_info` is stored in `us->extra` and tracks total sectors, sector size, and the last synthetic sense key/ASC/ASCQ.
- `jumpshot_bulk_read()` and `jumpshot_bulk_write()` wrap `usb_stor_bulk_transfer_buf()` for data endpoint transfers.
- `jumpshot_get_status()` sends a control request and expects status byte `0x50`.
- `jumpshot_read_data()` and `jumpshot_write_data()` perform sector transfers, using `usb_stor_access_xfer_buf()` to copy between bounce buffers and the SCSI scatter-gather buffer.

## Control Flow
- `jumpshot_probe()` calls `usb_stor_probe1()`, sets `us->transport_name`, `us->transport = jumpshot_transport`, `us->transport_reset = usb_stor_Bulk_reset`, limits max LUN to 1, and finishes with `usb_stor_probe2()`.
- `jumpshot_transport()` lazily allocates `struct jumpshot_info` and then dispatches on `srb->cmnd[0]`.
- `INQUIRY`, `READ_CAPACITY`, `MODE_SENSE`, `REQUEST_SENSE`, and removal/start-stop commands are handled locally with emulated payloads or status checks.
- `READ_10`, `READ_12`, `WRITE_10`, and `WRITE_12` decode LBA/count fields and call the low-level data helpers.
- On media-change checks, `START_STOP` probes the device with `jumpshot_id_device()` and sets either no sense or unit attention before returning.

## Dependencies
- Depends on usb-storage transport and protocol helpers from the local usb-storage stack: bulk/control transfer helpers, `fill_inquiry_response()`, `usb_stor_set_xfer_buf()`, and `usb_stor_access_xfer_buf()`.
- Uses SCSI opcode constants and sense/result values from the SCSI headers.
- Uses kernel allocation APIs for per-device state and temporary transfer buffers.

## Integration Points
- The module is integrated as a usb-storage subdriver with `module_usb_stor_driver()`.
- It bypasses the default SCSI transparent transport by installing `jumpshot_transport` directly into `us->transport`.
- SCSI scatter-gather integration is explicit in read/write data paths so the block layer sees normal SCSI transfer buffers.
- Reset, suspend, resume, disconnect, and reset-resume are delegated to common usb-storage callbacks.

## Risks
- Read/write paths allocate a bounce buffer and split transfers at 64 KiB; allocation failure or partial-transfer handling directly affects I/O reliability.
- Sector addressing is limited to classic ATA-style ranges; the code rejects LBAs above 28-bit range in the read path.
- Sense data is minimal and maintained in driver-private fields, so some failures can be under-described to the SCSI layer.
- The status byte expectation is device-specific and may fail on variants that are close but not identical to the original Jumpshot bridge.

## Test/Build Signals
- Build signals include successful inclusion of `unusual_jumpshot.h` and use of exported usb-storage helpers.
- Runtime debug messages expose command dispatch, LBA/count values, status bytes, and unknown command handling.
- Useful test coverage includes inquiry, capacity discovery, mode sense, request sense, status polling, read/write paths over scatter-gather buffers, media change, and reset recovery.
