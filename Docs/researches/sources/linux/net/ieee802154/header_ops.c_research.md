# Research: sources/linux/net/ieee802154/header_ops.c

## Purpose

`header_ops.c` implements IEEE 802.15.4 MAC header construction, parsing, peeking, command/beacon frame assembly, and maximum payload calculation. It is the shared header manipulation layer used by mac802154, 6LoWPAN, and netdevice paths.

## Important APIs and Data Structures

- Header builders are `ieee802154_hdr_push()`, `ieee802154_mac_cmd_push()`, and `ieee802154_beacon_push()`.
- Parsers are `ieee802154_hdr_pull()`, `ieee802154_mac_cmd_pl_pull()`, `ieee802154_hdr_peek_addrs()`, and `ieee802154_hdr_peek()`.
- Payload budget API is `ieee802154_max_payload()`.
- Internal helpers handle address fields, security headers, header lengths, and intra-PAN address omission.

## Control Flow

Header push starts with frame control and sequence number, serializes destination and source addresses, omits the source PAN ID for intra-PAN frames, optionally appends a security header, then pushes the completed header onto the skb. Pull/peek paths first validate minimum availability with `pskb_may_pull()` or tail-pointer checks, parse frame control/address modes, read security header lengths when present, and either consume or inspect the header.

MAC command and beacon helpers reserve header space, push the MAC header, reset skb MAC metadata, and append command or beacon payload structures. `ieee802154_max_payload()` subtracts computed MAC header, optional security header/auth tag, and MFR length from `IEEE802154_MTU`.

## Dependencies

The file depends on Linux IEEE 802.15.4 definitions, mac802154 types, IEEE 802.15.4 netdevice structures, skb manipulation APIs, and security-control constants.

## Integration Points

`6lowpan/tx.c` uses WPAN header creation and `ieee802154_max_payload()` to decide whether fragmentation is needed. Receive paths use peek helpers to obtain addressing without consuming headers. MAC command/beacon helpers support control-plane operations that build management frames.

## Risks

Address mode and intra-PAN handling must remain consistent between push and parse paths. Security header length calculation indexes by key ID mode, so malformed or unchecked key modes can corrupt parsing assumptions. Beacon support rejects pending address lists with `-EOPNOTSUPP`, which is a feature limitation. Payload budget errors can cause overlarge 802.15.4 frames or unnecessary fragmentation.

## Test and Build Signals

Build signals include exported GPL symbols resolving for mac802154 and 6LoWPAN users. Runtime signals include round-trip push/peek/pull correctness for short and extended addresses, valid intra-PAN PAN-ID omission, correct security-header parsing, accurate max-payload calculation, and rejected malformed or truncated skb headers.
