# Research: sources/linux/include/net/sctp/ulpevent.h

## Purpose
This header defines SCTP ULP event metadata and constructors used to deliver SCTP data and notifications upward to the sockets API.

## Important APIs/data structures
- `struct sctp_ulpevent` is packed to fit in `skb->cb`; it carries association/chunk pointers, receive memory length, MID/SSN, PPID/FSN, TSN, cumulative TSN, stream id, flags, and message flags.
- `sctp_event2skb()` and `sctp_skb2event()` convert between an skb and its embedded ULP event.
- Constructors create association-change, peer-address-change, remote-error, send-failed, shutdown, partial-delivery, adaptation, receive-message, auth-key, sender-dry, stream-reset, association-reset, stream-change, and reassembled events.
- Readers export sndrcvinfo, rcvinfo, and nxtinfo into `msghdr` control data.
- Subscription helpers set, clear, and test notification bits.

## Control flow
State-machine and ULP queue paths construct an event, attach it to an skb, and queue it for socket receive. When userspace receives a message, readers translate event fields into ancillary data if subscribed. Non-notification receive data is always enabled; notification delivery is gated by subscription bits.

## Dependencies
The header depends on SCTP association/chunk types, skb control-buffer layout, socket message headers, notification type constants, and ULP queue reassembly support.

## Integration points
It integrates the SCTP state machine and `sctp_ulpq` with socket receive paths. `sctp_skb_set_owner_r()` in `sctp.h` reads event memory length from this structure for receive accounting.

## Risks
The structure is explicitly size-constrained by `skb->cb`; adding fields can break memory overlays. Subscription bit shifts assume notification types are within `SCTP_SN_TYPE_BASE..MAX`. Receive memory accounting depends on correct `rmem_len`.

## Test/build signals
Runtime signals include SCTP notifications under subscribed/unsubscribed modes, ancillary data delivery, receive message reassembly, send-failed events, stream reset/change notifications, and receive-buffer accounting.
