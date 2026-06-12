# Research: sources/linux/drivers/usb/image/microtek.h

## Purpose
Defines the private data structures and constants used by the Microtek USB scanner driver to carry one active SCSI-over-USB transfer and describe a probed scanner instance.

## Important APIs/Data Structures
`mts_scsi_cmnd_callback` names the completion callback shape for SCSI commands. `struct mts_transfer_context` stores the active `struct scsi_cmnd`, final callback, transfer data pointer/length/pipe, current scatterlist entry, and a one-byte SCSI status buffer. `struct mts_desc` stores list links, USB device/interface pointers, endpoint addresses, SCSI host pointer, the single URB, and embedded transfer context. Endpoint constants define expected command, response, and image endpoint numbers, and `MTS_SCSI_ERR_MASK` clears the status-byte bits in a SCSI result.

## Control Flow
The header has no executable flow. `microtek.c` fills `struct mts_desc` during USB probe, updates the embedded transfer context for each queued SCSI command, and uses the endpoint constants to warn about nonstandard scanner layouts.

## Dependencies
Depends on SCSI command, scatterlist, USB device/interface, URB, and SCSI host types supplied by `microtek.c` includes. The header itself intentionally stays small and private to this driver.

## Integration Points
This is the private contract between the USB probe path, SCSI queue path, and URB completion callbacks in `microtek.c`. The `hostdata[0]` pointer in the SCSI host stores a `struct mts_desc`, making these structures the bridge from SCSI callbacks back to USB state.

## Risks
The context models one active transfer and one current scatterlist pointer, matching the driver's `can_queue = 1` assumption. If queue depth or parallel URB use changed, this structure would need concurrency-safe separation per request. Endpoint constants are expectations, not discovery rules, so they should not be treated as guaranteed by all devices.

## Test/Build Signals
Build signals are successful inclusion by `microtek.c` and matching field usage in SCSI/USB code. Runtime signals are correct endpoint assignment, status-byte handling, and stable scatter-gather progression through `curr_sg`.
