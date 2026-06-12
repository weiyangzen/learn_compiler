# Research: sources/linux/net/x25/x25_facilities.c

## Purpose

`x25_facilities.c` parses, creates, negotiates, and constrains X.25 facilities carried in call setup and acceptance packets.

## Important APIs/Data Structures

- `x25_parse_facilities()` reads regular and DTE facilities from an skb.
- `x25_create_facilities()` serializes facilities into a packet buffer.
- `x25_negotiate_facilities()` compares requested facilities against listener defaults.
- `x25_limit_facilities()` applies neighbour-specific limits, especially standard sequence window limits.
- Data structures include `struct x25_facilities`, `struct x25_dte_facilities`, and facility mask bits such as `X25_MASK_PACKET_SIZE`.

## Control Flow

Parsing reads the length byte, walks class A/B/C/D facility entries, fills reverse charging, throughput, packet size, window size, and DTE address extension fields, and records present facilities in a mask. Creation emits only fields enabled by the facility mask, including DTE service markers when needed. Negotiation starts with local defaults, parses the peer request, rejects unacceptable reverse charging, and negotiates throughput, packet size, and window size downward. Limiting clamps window sizes to 7 when the neighbour is not using extended sequence numbering.

## Dependencies

The file depends on sk_buff pull safety, X.25 constants from `net/x25.h`, socket-private `struct x25_sock`, and neighbour extended-mode state.

## Integration Points

`af_x25.c` uses negotiation for incoming calls and serialization for outgoing call requests. `x25_in.c` parses facilities from call accepted frames. `x25_subr.c` serializes facilities in internally generated call request and call accepted packets.

## Risks

Facility parsing is packet-input facing and must reject truncated class entries. Unknown facilities are logged and skipped, but malformed class D lengths can reject the call. Reverse charging semantics are subtle. DTE address extension lengths are stored separately from packed bytes, so length validation must remain strict.

## Test/Build Signals

Tests should cover empty facilities, class A/B/D entries, malformed short entries, reverse charging rejection, standard-versus-extended window limiting, and round-tripping `x25_create_facilities()` with masks.
