# Research: sources/linux/net/sctp/ipv6.c

## Purpose

`ipv6.c` provides SCTP's IPv6 address-family and protocol-family implementation. It handles IPv6 address notifications, ICMPv6 errors, route/source-address selection, IPv6 transmission, sockaddr conversions, v4-mapped behavior, socket registration, and IPv6 protocol registration.

## Important APIs/Data Structures

- `sctp_af_inet6` is the `struct sctp_af` implementation for AF_INET6. It supplies xmit, route lookup, address conversion, validation, availability, ECN, proc address dumping, and skb interface-index helpers.
- `sctp_pf_inet6` is the `struct sctp_pf` implementation for PF_INET6 sockets. It handles msgname construction, bind/send verification, supported address parameter types, v4-mapped user conversion, and socket address copy helpers.
- `sctp_inet6addr_event()` tracks IPv6 address add/delete events in `net->sctp.local_addr_list` and queues auto-ASCONF notifications with `sctp_addr_wq_mgmt()`.
- `sctp_v6_err()` and `sctp_udp_v6_err()` convert ICMPv6 and UDP-encapsulated ICMPv6 errors into SCTP transport actions.
- `sctp_v6_xmit()` sends native SCTP with `ip6_xmit()` or UDP-encapsulated SCTP with `udp_tunnel6_xmit_skb()`.
- `sctp_v6_get_dst()` resolves dst entries and selects acceptable source addresses from the association bind list.

## Control Flow

IPv6 protocol receive enters through `sctp6_rcv()`, which clears the encapsulation port and delegates to `sctp_rcv()`. ICMPv6 errors enter `sctp_v6_err()`, temporarily adjust skb header offsets to the embedded SCTP packet, use `sctp_err_lookup()` for association validation, then call `sctp_v6_err_handle()` for packet-too-big, unknown-next-header, redirect, or general error propagation.

Outbound routing begins in `sctp_v6_get_dst()`. It builds a `flowi6`, accounts for link-local scope, flow labels, bound devices, source address overrides, and IPv6 tx options, then performs route lookup. For associations without explicit source address, it checks the selected route source against the bind list; if it is unsuitable, it walks bound IPv6 addresses and chooses a source/dst pair that routes and best matches destination scope/prefix.

Socket/protocol registration is split into `sctp_v6_pf_init()`, `sctp_v6_protosw_init()`, and `sctp_v6_add_protocol()`, with matching exit functions.

## Dependencies

The file depends on IPv6 core APIs (`ip6_xmit`, `ip6_dst_lookup_flow`, addrconf notifiers, `ipv6_chk_addr`, flow labels, `inet6_sk`), UDP tunnel helpers, SCTP core registration APIs from `protocol.c`, and common input/error helpers from `input.c`.

## Integration Points

- Registers AF/PF hooks consumed by generic SCTP code in `input.c`, `output.c`, `proc.c`, bind/connect code, and association setup.
- Shares local-address and auto-ASCONF queue handling with IPv4 code in `protocol.c`.
- Provides `sctpv6_prot` socket protocol entries for `SOCK_SEQPACKET` and `SOCK_STREAM`.
- Installs `inet6_protocol` handlers so IPv6 packets and ICMPv6 errors reach SCTP.

## Risks

Source address and scope handling is high risk for link-local addresses, v4-mapped addresses, IPv6-only sockets, bound devices, and nonlocal bind settings. Route cache references and dst release paths must remain balanced. UDP encapsulation must correctly set inner headers and GSO tunnel checksum flags. ICMPv6 handling depends on embedded packet validation in `input.c`; offset mistakes can misidentify associations.

## Test/Build Signals

Requires `CONFIG_IPV6` SCTP build coverage. Runtime signals include IPv6 SCTP connect/bind tests, link-local bind/send validation, v4-mapped address behavior with and without `IPV6_V6ONLY`, PMTU packet-too-big handling, redirect handling, UDP-encapsulated IPv6 SCTP, and `/proc/net/sctp/*` rendering of IPv6 addresses.
