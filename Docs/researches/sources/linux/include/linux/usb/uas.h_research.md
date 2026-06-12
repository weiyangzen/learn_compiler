# Research: sources/linux/include/linux/usb/uas.h

## Purpose
Defines kernel-side USB Attached SCSI protocol data structures and constants. It describes Information Units, tags, task management values, response formats, and stream endpoint usage descriptors shared by UAS host and gadget code.

## Important APIs/Data Structures
Important structures are `iu`, `command_iu`, `task_mgmt_iu`, `sense_iu`, `response_iu`, and `usb_pipe_usage_descriptor`. Enums define IU IDs, task-management functions, response codes, and pipe usage roles.

## Control Flow
UAS code builds command or task-management IUs, sends them over command streams, receives status/sense/response IUs, and maps tags back to SCSI commands. Endpoint descriptors identify command, status, data-in, and data-out pipe usage.

## Dependencies
Includes SCSI headers `scsi/scsi.h` and `scsi/scsi_cmnd.h`. The layout depends on USB descriptor packing expectations and SCSI command/tag semantics.

## Integration Points
Used by the UAS transport driver and any USB storage path that needs protocol-level IU layouts. It bridges USB streaming endpoints with the Linux SCSI midlayer.

## Risks
Structure layout and endianness must match the UAS specification; accidental padding or tag mismatch can corrupt command completion. Task-management response handling must be conservative because failures can desynchronize SCSI error recovery.

## Test/Build Signals
Build signals are UAS driver compilation and sparse/packing checks. Runtime tests should cover command completion, sense data, task abort/reset functions, stream endpoint discovery, and fallback behavior for noncompliant devices.
