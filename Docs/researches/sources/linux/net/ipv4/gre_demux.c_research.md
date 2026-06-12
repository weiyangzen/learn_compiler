# Research: sources/linux/net/ipv4/gre_demux.c

## Purpose
`gre_demux.c` implements the IPv4 GRE protocol demultiplexer. It registers an IPv4 protocol handler for `IPPROTO_GRE`, parses GRE headers for tunnel users, and dispatches received packets or ICMP errors to version-specific `struct gre_protocol` handlers.

## Important APIs and Data Structures
- `static const struct gre_protocol __rcu *gre_proto[GREPROTO_MAX]` is the RCU-protected handler table indexed by GRE version.
- `gre_add_protocol(const struct gre_protocol *proto, u8 version)` installs one handler for a GRE version using `cmpxchg()`.
- `gre_del_protocol(const struct gre_protocol *proto, u8 version)` removes a handler and waits for RCU readers.
- `gre_parse_header(struct sk_buff *skb, struct tnl_ptk_info *tpi, bool *csum_err, __be16 proto, int nhs)` validates and decodes GRE flags, protocol, key, sequence, checksum, WCCP, and ERSPAN session key behavior.
- `net_gre_protocol` provides `.handler = gre_rcv` and `.err_handler = gre_err` to the IPv4 protocol table.

## Control Flow
Module initialization calls `inet_add_protocol(&net_gre_protocol, IPPROTO_GRE)`. On packet receive, `gre_rcv()` verifies that enough GRE bytes are available, derives the GRE version from the second byte, looks up a registered `gre_protocol` under RCU, and calls its `handler`. Missing handlers increment no-handler stats and drop; malformed or unsupported versions increment dropped stats and drop.

Error handling in `gre_err()` reads the original inner GRE version from the ICMP-quoted packet, looks up the version-specific handler table, and calls the registered `err_handler` if available. Unsupported versions or missing error handlers return errors to the caller.

`gre_parse_header()` is a shared parser used by GRE tunnel implementations. It rejects unsupported version/routing flags, calculates header length from GRE flags, validates checksum if present, extracts key and sequence fields, special-cases WCCP protocol interpretation, and derives ERSPAN keys from inner ERSPAN headers for ERSPAN protocol values.

## Dependencies
- IPv4 protocol registration through `<net/protocol.h>` and `inet_add_protocol()` / `inet_del_protocol()`.
- GRE definitions and helpers from `<net/gre.h>` including flag conversion and header length calculation.
- Tunnel packet metadata via `struct tnl_ptk_info`.
- ERSPAN helpers from `<net/erspan.h>`.
- skb pull/checksum helpers, RCU, and network device stats.

## Integration Points
- GRE tunnel modules register version handlers with `gre_add_protocol()` and unregister with `gre_del_protocol()`.
- `gre_offload.c` separately registers GSO/GRO offload callbacks for `IPPROTO_GRE`; it does not replace this receive demux path.
- ICMP delivery uses `gre_err()` through the IPv4 protocol table.
- ERSPAN and WCCP tunnel users rely on `gre_parse_header()` normalizing keys and protocol values.

## Risks
- Handler table updates rely on exact pointer matching and RCU synchronization. A module that unregisters with the wrong pointer receives `-EBUSY` and leaves the old handler installed.
- Header parsing must preserve pull boundaries. GRE options, WCCP extra bytes, and ERSPAN header peeks are all malformed-packet risk points.
- GRE checksum validation can either convert checksum state or signal `csum_err`; callers must interpret the return and optional flag consistently.
- `gre_rcv()` reads version from raw skb data after a fixed 12-byte pull. Future GRE variants with shorter required access must preserve this assumption or adjust validation.

## Test and Build Signals
- Module load should log and successfully register `IPPROTO_GRE`; failure from `inet_add_protocol()` returns `-EAGAIN`.
- Handler registration tests should verify duplicate version registration returns `-EBUSY` and invalid versions return `-EINVAL`.
- Packet tests should cover plain GRE, GRE key, GRE sequence, GRE checksum pass/fail, WCCP, ERSPAN, unsupported version, and no registered handler.
- Error-path tests should confirm ICMP errors dispatch only when a version-specific `err_handler` is installed.
