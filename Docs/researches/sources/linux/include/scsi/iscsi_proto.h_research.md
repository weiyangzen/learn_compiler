# Research: sources/linux/include/scsi/iscsi_proto.h

## Purpose
`iscsi_proto.h` defines RFC 3720 iSCSI protocol constants, serial number arithmetic helpers, 24-bit length helpers, opcodes, PDU header layouts, flags, status/reason codes, negotiation limits, and text key/value sizing.

## Important APIs/Data Structures
Base constants define protocol version, listen port, BHS length, CRC length, and padding length. Serial number helpers are `iscsi_sna_lt()`, `iscsi_sna_lte()`, `iscsi_sna_gt()`, and `iscsi_sna_gte()`. Macros `ntoh24`, `hton24`, and `zero_data` handle 3-byte lengths. `itt_t` represents initiator task tags with helpers `build_itt()`, `get_itt()`, and `RESERVED_ITT`.

PDU structures include `iscsi_hdr`, AHS headers, SCSI command/response, async event, NOP-Out/In, task management request/response, R2T, data out/in response, text request/response, login request/response, logout request/response, SNACK, and reject. Macros define opcodes, command/task/login/logout/data/SNACK flags, status classes/details, reject reasons, and default/min/max negotiated lengths.

## Control Flow
iSCSI code parses the 48-byte Basic Header Segment, masks opcode bits, reads 24-bit data length, dispatches to the matching PDU structure, and applies RFC serial-number arithmetic for CmdSN, StatSN, DataSN, and related windows. Login and text PDUs carry negotiation key/value data; full feature phase uses SCSI command/data/response, R2T, task management, logout, NOP, async, SNACK, and reject PDUs.

## Dependencies
The header depends on Linux fixed-width/endian types and `scsi/scsi.h` for `struct scsi_lun` and CDB sizing. It is included by the iSCSI netlink ABI header and protocol implementations.

## Integration Points
Kernel iSCSI initiator/target and offload transports use these definitions for wire encode/decode. `iscsi_if.h` references these protocol constants while exposing management operations to userspace.

## Risks
PDU structures are wire layouts with mixed endian fields and 24-bit lengths, making conversion mistakes common. Serial number comparisons must use the provided signed-difference helpers to handle wraparound. `hton24` is a statement macro and should be used carefully in expression contexts.

## Test/Build Signals
Build signals include protocol code compiling all PDU casts and flag masks. Runtime signals include successful login negotiation, correct data length parsing, sequence window wraparound behavior, digest/padding handling, SCSI command completion, task management, SNACK recovery, and reject generation for malformed PDUs.
