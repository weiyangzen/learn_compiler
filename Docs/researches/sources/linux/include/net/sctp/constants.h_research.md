# Research: sources/linux/include/net/sctp/constants.h

## Purpose
This header centralizes SCTP protocol constants, event/state enums, timeout defaults, address-scope policy, retransmission reasons, PLPMTUD parameters, and AUTH identifiers.

## Important APIs/data structures
- Stream defaults include `SCTP_MAX_STREAM`, `SCTP_DEFAULT_OUTSTREAMS`, and `SCTP_DEFAULT_INSTREAMS`.
- Event domains are modeled with `enum sctp_event_type`, `enum sctp_event_timeout`, `enum sctp_event_other`, `enum sctp_event_primitive`, and `union sctp_subtype`.
- Protocol state is represented by `enum sctp_state` and socket state by `enum sctp_sock_state`.
- Error and transport decisions include `enum sctp_ierror`, `enum sctp_xmit`, `enum sctp_transport_cmd`, `enum sctp_retransmit_reason`, and `enum sctp_lower_cwnd`.
- Constants define TSN map sizing, duplicate TSN/SACK gap limits, default RTO/SACK/heartbeat/cookie values, PMTU bounds, UDP tunneling port, AUTH HMAC ids, and AUTH random/chunk limits.

## Control flow
The header itself has little runtime control flow, but its constructors build `union sctp_subtype` values for state-machine dispatch. State-machine lookup and command execution rely on these enum values being dense where array indexing is used and explicitly bounded by `*_MAX`/`*_NUM_*` macros.

## Dependencies
It includes SCTP UAPI headers, IPv6 types, and TCP state constants. It also relies on IPv4 helper macros through address-scope predicates used by `IS_IPV4_UNUSABLE_ADDRESS()`.

## Integration points
`sm.h`, `command.h`, `structs.h`, `sctp.h`, AUTH, TSN map, transport, and stream code all consume these constants. SNMP and user-visible status translation use the declared name tables and mapping functions.

## Risks
Changing enum order or max macros can break state-machine tables, timer arrays, and userspace state mappings. TSN map sizing has protocol limits tied to 16-bit SACK gap blocks. Timeout constants and PMTU bounds affect interoperability and congestion behavior.

## Test/build signals
Build signals include SCTP table initializers and array bounds using `SCTP_NUM_*`. Runtime signals include association state transitions, timer expiration handling, SACK gap generation, AUTH negotiation, PLPMTUD probing, and socket state reporting.
