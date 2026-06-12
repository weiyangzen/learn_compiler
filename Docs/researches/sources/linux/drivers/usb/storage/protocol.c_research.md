# Research: sources/linux/drivers/usb/storage/protocol.c

## Purpose
`protocol.c` contains common usb-storage protocol handlers and transfer-buffer utilities. It adapts SCSI command formatting for selected USB storage subclasses and provides scatter-gather copy helpers used by subdrivers that synthesize or consume SCSI data buffers.

## Important APIs/Data Structures
- `usb_stor_pad12_command()` pads commands shorter than 12 bytes and invokes the transport.
- `usb_stor_ufi_command()` pads UFI commands to exactly 12 bytes and adjusts known allocation lengths for `INQUIRY`, `MODE_SENSE_10`, and `REQUEST_SENSE`.
- `usb_stor_transparent_scsi_command()` forwards SCSI commands unchanged to the transport and is exported.
- `usb_stor_access_xfer_buf()` copies to or from a `scsi_cmnd` scatter-gather buffer while updating scatterlist and offset cursor state.
- `usb_stor_set_xfer_buf()` writes a linear buffer into the SCSI transfer buffer and sets residual count.

## Control Flow
- Protocol handlers receive a `scsi_cmnd` and `us_data`, normalize the command if needed, and call `usb_stor_invoke_transport()`.
- Scatter-gather access begins at a supplied `scatterlist` and offset or defaults to the command's SG list.
- `sg_miter_start()`, `sg_miter_skip()`, and `sg_miter_next()` walk mapped segments until the requested byte count is copied or the SG list is exhausted.
- `usb_stor_set_xfer_buf()` bounds the copy to `scsi_bufflen(srb)`, delegates to `usb_stor_access_xfer_buf()`, and records residue for short copies.

## Dependencies
- Uses SCSI command definitions and `struct scsi_cmnd`.
- Uses Linux scatter-gather mapping iterator APIs.
- Calls usb-storage transport entry point `usb_stor_invoke_transport()`.
- Exports selected helpers to GPL usb-storage submodules.

## Integration Points
- Subdrivers use `usb_stor_set_xfer_buf()` for emulated `INQUIRY`, `READ_CAPACITY`, `REQUEST_SENSE`, and mode-sense responses.
- Data-moving subdrivers use `usb_stor_access_xfer_buf()` to bridge bounce buffers and SCSI SG buffers.
- `usb_stor_transparent_scsi_command()` is the fallback protocol handler for devices that accept normal SCSI CDBs.

## Risks
- Command padding assumes `scsi_cmnd.cmnd` has at least 12 bytes available, as documented in the comments.
- Incorrect `enum xfer_buf_dir` use reverses copy direction and can corrupt data.
- Scatterlist cursor updates must remain correct across partial copies; callers rely on this for chunked transfers.
- Residual handling in `usb_stor_set_xfer_buf()` affects upper-layer interpretation of short emulated responses.

## Test/Build Signals
- Build signals include exported GPL symbols matching declarations in `protocol.h`.
- Runtime behavior is visible indirectly through successful UFI/transparent command handling and correct synthetic response lengths.
- Tests should cover command padding, UFI allocation-length adjustment, SG copy in both directions, multi-segment partial copies, and residual count on short responses.
