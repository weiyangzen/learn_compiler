# Research: sources/linux/include/linux/usb/storage.h

## Purpose
Defines USB mass-storage subclass/protocol constants and Bulk-Only Transport command/status wrappers.

## Important APIs/Data Structures
Subclass constants include RBC, 8020, QIC, UFI, 8070, SCSI, and vendor-specific transports. Protocol constants include CBI, CB, Bulk-Only, UAS, and several legacy bridges. `struct bulk_cb_wrap` is the 31-byte command block wrapper; `struct bulk_cs_wrap` is the 13-byte command status wrapper. Constants define signatures, flags, status values, reset/get-max-LUN requests, and max LUN limit.

## Control Flow
The USB storage driver matches class/subclass/protocol, sends SCSI commands inside CBWs over bulk OUT, transfers data if needed, then reads CSWs over bulk IN and handles reset or max-LUN class requests.

## Dependencies
Depends on USB mass-storage class specifications and packed little-endian structures in the consuming driver.

## Integration Points
Integrates USB storage devices with the SCSI midlayer and transport-specific unusual-device handling.

## Risks
CBW/CSW structures are wire ABI; length, signature, tag, residue, and status validation are critical. Legacy subclass/protocol constants can trigger specialized paths for non-standard bridges.

## Test/Build Signals
Signals include BOT command success/failure/phase-error handling, reset recovery, max-LUN request behavior, SCSI device discovery, UAS-vs-BOT matching, and malformed CSW rejection.
