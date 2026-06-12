# Research: sources/linux/include/uapi/scsi/scsi_netlink_fc.h

## Purpose
This header defines Fibre Channel transport netlink event messages on top of the generic SCSI netlink header. It provides the FC async event message type and event envelope for kernel-to-userspace notifications.

## Important APIs and Data Structures
The main message type is `FC_NL_ASYNC_EVENT`. `FC_NL_MSGALIGN` mirrors generic 8-byte message alignment. `struct fc_nl_event` embeds `struct scsi_nl_hdr` as its first member, then carries event timestamp seconds, vendor ID, host number, payload length, event number, event code, and either a single 32-bit event word or a flexible byte payload.

## Control Flow
The FC transport initializes the embedded SCSI netlink header with transport `SCSI_NL_TRANSPORT_FC`, sets `FC_NL_ASYNC_EVENT`, fills event metadata, and posts the message to the FC events group. Userspace receives the generic SCSI transport message, recognizes FC transport/message type, then decodes `fc_nl_event` and optional vendor payload according to `event_datalen`.

## Dependencies
It includes `linux/types.h` and `scsi/scsi_netlink.h`. Vendor ID formatting and the common header/magic/version contract come from the generic SCSI netlink header.

## Integration Points
This is consumed by FC event listeners and management daemons that monitor adapter/fabric events. It complements `scsi_bsg_fc.h`: BSG is the request/response management path, while this header describes asynchronous event delivery.

## Risks
The embedded `scsi_nl_hdr` must remain first for generic dispatch. `event_datalen` controls interpretation of a flexible payload and must be checked against the netlink message length. Vendor-specific events require separate schema knowledge and cannot be blindly decoded from this header alone.

## Test and Build Signals
Validation should include userspace include tests, `offsetof(struct fc_nl_event, snlh) == 0`, alignment checks, and sample event decoding for fixed `event_data` and flexible payload forms. Negative tests should cover short `event_datalen` and unknown `event_code` values.
