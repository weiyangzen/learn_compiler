# Research: sources/linux/include/uapi/linux/pktcdvd.h

## Purpose
Defines the packet-writing DVD control ioctl ABI for setting up, tearing down, and querying pktcdvd writer devices.

## Important APIs/Data Structures
`struct pkt_ctrl_command` carries the command, target packet device, backing block device, and result fields. `PKT_CTRL_CMD_SETUP`, `PKT_CTRL_CMD_TEARDOWN`, `PKT_CTRL_CMD_STATUS`, `MAX_WRITERS`, `PKT_CTRL_CMD`, and `PACKET_IOCTL_MAGIC` are the exported controls.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 1 ioctl-style command encodings. Representative structs: `pkt_ctrl_command`. Representative enums: none found in this header. Representative macros: `_UAPI__PKTCDVD_H`, `PACKET_DEBUG`, `MAX_WRITERS`, `PKT_RB_POOL_SIZE`, `PACKET_WAIT_TIME`, `PACKET_CDR`, `PACKET_CDRW`, `PACKET_DVDR`, `PACKET_DVDRW`, `PACKET_WRITABLE`, `PACKET_NWA_VALID`, `PACKET_LRA_VALID`, `PACKET_MERGE_SEGS`, `PACKET_DISC_EMPTY`, `PACKET_DISC_INCOMPLETE`, `PACKET_DISC_COMPLETE`.

## Control Flow
A userspace management tool opens the control node, fills `pkt_ctrl_command`, and issues `PACKET_CTRL_CMD`; the kernel interprets the command as setup, teardown, or status and returns status in the same struct.

## Dependencies
Depends on `linux/types.h` and `linux/ioctl.h` for fixed-width ABI types and ioctl encoding. Direct includes: `linux/types.h`. Include guard: `_UAPI__PKTCDVD_H`. Representative ioctl commands: `PACKET_CTRL_CMD`.

## Integration Points
Integrated with the pktcdvd block driver and legacy packet-writing utilities that map writable optical media to packet devices.

## Risks
Device-name array sizing, maximum writer count, and in/out command semantics are fixed ABI. Incorrect validation can expose stale device state or bind the wrong block device.

## Test/Build Signals
Signals include userspace compile checks, ioctl number stability, setup/status/teardown smoke tests against pktcdvd when enabled, and negative tests for invalid writer indices or device names.
