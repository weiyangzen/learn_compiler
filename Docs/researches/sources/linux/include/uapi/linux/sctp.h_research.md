# Research: sources/linux/include/uapi/linux/sctp.h

## Purpose
`sctp.h` defines the userspace ABI for the Stream Control Transmission Protocol. It exposes SCTP socket options, ancillary message formats, notification records, association identifiers, address management operations, authentication controls, stream reset/add-stream controls, schedulers, and UDP encapsulation settings.

## Important APIs/Data Structures
The header defines `sctp_assoc_t`, association selectors, many `SCTP_*` socket option numbers, send/receive flags, and notification type constants. Important structures include `sctp_initmsg`, `sctp_sndrcvinfo`, `sctp_sndinfo`, `sctp_rcvinfo`, `sctp_nxtinfo`, event subscription records, association/address parameter structures, authentication key/chunk structures, status and peer-address info records, notification unions for association, peer address, send failure, shutdown, adaptation, partial delivery, authentication, sender dry, stream reset/change, and `sctp_info`. It also defines `sctp_reset_streams`, `sctp_add_streams`, `sctp_event`, `sctp_udpencaps`, scheduler types, and probe interval configuration.

## Control Flow
Userspace configures an SCTP socket with setsockopt, binds or connects one or more addresses, sends messages with SCTP ancillary metadata, receives data and notifications, and manages associations over their lifecycle. The kernel interprets options per association or endpoint, emits notifications as protocol events occur, and applies stream, authentication, congestion, heartbeat, and address-state changes.

## Dependencies
The header depends on Linux fixed-width types and `linux/socket.h`. It maps directly to SCTP protocol concepts and Linux socket option plumbing.

## Integration Points
Integration points include SCTP applications, telecom signaling stacks, `lksctp-tools`, socket tests, network namespaces, firewall/NAT paths, and kernel SCTP protocol implementation.

## Risks
SCTP has a very broad ABI with legacy and newer variants of similar structures. Option length, association scoping, endian handling for ports/addresses, and notification union decoding are common sources of bugs. Authentication keys and stream resets are security- and state-sensitive, and UDP encapsulation changes can affect interoperability.

## Test/Build Signals
Signals include UAPI and `lksctp-tools` builds, one-to-one and one-to-many socket tests, multihoming address add/remove tests, notification decoding tests, auth key lifecycle tests, stream reset/add-stream tests, UDP encapsulation tests, and compat layout checks.

