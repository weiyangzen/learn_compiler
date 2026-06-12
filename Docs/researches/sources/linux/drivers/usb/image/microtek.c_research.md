# Research: sources/linux/drivers/usb/image/microtek.c

## Purpose
Implements a USB-to-SCSI host driver for Microtek ScanMaker X6-style USB scanners. It registers both as a USB driver and a SCSI host, translating SCSI scanner commands into a vendor-specific USB bulk command/data/status sequence.

## Important APIs/Data Structures
`struct mts_desc` from `microtek.h` holds the USB device/interface, endpoint numbers, SCSI host, a single URB, and transfer context. `struct mts_transfer_context` tracks the active SCSI command, data pointer, data pipe, current scatterlist segment, status byte, and final callback. The SCSI integration uses `mts_scsi_host_template`, `mts_scsi_queuecommand()`, `mts_scsi_abort()`, and `mts_scsi_host_reset()`. USB lifecycle is handled by `mts_usb_probe()` and `mts_usb_disconnect()`.

## Control Flow
Probe verifies exactly three bulk endpoints, records one bulk OUT endpoint plus two bulk IN endpoints, allocates the descriptor/URB/status byte, allocates a SCSI host, stores `mts_desc` in hostdata, adds the host, scans it, and attaches the descriptor to the USB interface. Queuecommand rejects nonzero target/channel/LUN, sends the raw SCSI CDB to the OUT endpoint, builds data direction from command opcode and the READ IMAGE signature, transfers data through response or image endpoints, reads one status byte, then calls `scsi_done`. Scatter-gather requests walk segments with `mts_do_sg()`. Disconnect kills the URB, removes the SCSI host, and frees USB/SCSI resources.

## Dependencies
Depends on the USB core, SCSI midlayer, scatterlist helpers, URB callbacks, and the local `microtek.h` structures. It includes SCSI command constants, host allocation/registration, SCSI error-handler hooks, and USB bulk endpoint helpers.

## Integration Points
The scanner appears to userspace as a SCSI scanner device after `scsi_scan_host()`. The USB interface match table covers multiple Microtek-compatible VID/PID pairs. The driver bridges SCSI command completion to USB URB completion by storing the active SCSI command in `desc->context`.

## Risks
The driver has `can_queue = 1` and a single shared URB, so queueing assumptions depend on SCSI serialization. Endpoint ordering is inferred from enumeration order; unexpected endpoint layout can choose the wrong response/image pipe. Data direction is derived from a static opcode bitmap instead of `sc_data_direction`. The historical notes call out limited testing with multiple scanners and big-endian machines.

## Test/Build Signals
Build signals include successful SCSI host template wiring and USB driver registration. Runtime signals include endpoint-count warnings, warnings when endpoint numbers differ from expected `0x1/0x2/0x3`, SCSI host scan visibility, URB submission failures, abort/reset behavior, and status-byte propagation into `srb->result`.
