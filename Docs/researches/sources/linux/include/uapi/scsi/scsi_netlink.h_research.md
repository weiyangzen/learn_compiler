# Research: sources/linux/include/uapi/scsi/scsi_netlink.h

## Purpose
This header defines the generic SCSI transport netlink UAPI used for outbound SCSI transport events and vendor messages. It provides the common netlink message type, multicast group definitions, shared message header, vendor-message envelope, and helper macros.

## Important APIs and Data Structures
`SCSI_TRANSPORT_MSG` identifies the netlink message type used by SCSI transport events. `SCSI_NL_GRP_FC_EVENTS` and `SCSI_NL_GRP_CNT` define multicast group availability. `struct scsi_nl_hdr` carries version, transport ID, magic, message type, and message length with 64-bit alignment.

Other exports include version/magic constants, transport IDs such as `SCSI_NL_TRANSPORT_FC`, generic message type `SCSI_NL_SHOST_VENDOR`, `SCSI_NL_MSGALIGN`, `struct scsi_nl_host_vendor_msg`, vendor ID masks (`SCSI_NL_VID_TYPE_*`), and `INIT_SCSI_NL_HDR`.

## Control Flow
Kernel transport code initializes `scsi_nl_hdr`, appends a transport- or vendor-specific payload, aligns message size to 8 bytes, and broadcasts or sends through netlink. Userspace filters by netlink type/group, validates header version and magic, dispatches by transport and message type, then parses the trailing payload.

## Dependencies
It includes `linux/netlink.h` and `linux/types.h`. FC-specific netlink definitions in `scsi_netlink_fc.h` embed this header as the first member of their event structure.

## Integration Points
This is the base layer for SCSI transport event families, especially FC events in the listed subset. Vendor-specific host messages share the same vendor ID formatting as FC BSG vendor commands, allowing drivers and userspace tools to agree on PCI vendor-based identifiers.

## Risks
Netlink messages require strict length validation because payloads follow fixed headers. The aligned header is ABI-sensitive; removing alignment or changing field widths would break userspace listeners. Vendor IDs pack a type byte in the high bits of a 64-bit value, so callers must mask and compare correctly.

## Test and Build Signals
Tests should compile a userspace listener, validate `INIT_SCSI_NL_HDR` output, and check alignment from `SCSI_NL_MSGALIGN`. Event-fuzz tests should reject wrong magic/version, short headers, unsupported transports, and inconsistent `msglen` values.
