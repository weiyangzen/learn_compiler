# Research: sources/linux/net/dsa/tag_ocelot.c

## Purpose
This file implements Ocelot and Seville DSA taggers using the native NPI injection/extraction frame header. It builds hardware-specific injection headers on TX and parses extraction headers on RX while preserving classified VLAN and timestamp metadata.

## Important APIs/Data Structures
- `ocelot_xmit_common()` fills shared Ocelot/Seville injection metadata: bypass, source, QoS class, VLAN TCI, tag type, and optional PTP rewrite operation.
- `ocelot_xmit()` and `seville_xmit()` differ in prefix and destination-field programming.
- `ocelot_rcv()` parses source port, QoS class, VLAN TCI/tag type, and rewrite value.
- `ocelot_netdev_ops` and `seville_netdev_ops` register `DSA_TAG_PROTO_OCELOT` and `DSA_TAG_PROTO_SEVILLE`.

## Control Flow
- TX queries VLAN/tag information, maps skb priority to traffic class, pushes injection header and short prefix, fills IFH fields, and encodes destination port mask.
- RX repositions skb data to expose the extraction header, removes prefix/header bytes from the data path and checksum, parses IFH fields, maps source port to a DSA user netdev, marks forwarding offload, stores QoS and timestamp low bits, and optionally replaces VLAN hwaccel metadata with classified VLAN data.

## Dependencies
- Uses Ocelot helpers from `linux/dsa/ocelot.h` and local `tag.h`.
- Depends on DSA user lookup, VLAN filtering state, Ocelot PTP rewrite helpers, and skb checksum adjustment helpers.

## Integration Points
- Registered as two protocols via `module_dsa_tag_drivers()`.
- Interfaces with Ocelot hardware classification by reflecting VCAP VLAN modification results into Linux VLAN metadata.
- PTP timestamp data is stored in `OCELOT_SKB_CB(skb)`.

## Risks
- RX performs several pointer moves and checksum updates; incorrect ordering can corrupt skb layout.
- Reflected frames from sockets on the bare conduit are intentionally dropped when source port maps to no user.
- VLAN metadata replacement is conditional on VLAN filtering and exact TPID match.
- Ocelot and Seville share most code but use different destination field setters.

## Test/Build Signals
- Build signal includes both Ocelot and Seville tag aliases.
- Runtime tests should cover VLAN-aware and VLAN-unaware RX, PTP rewrite metadata, priority mapping, reflected conduit frames, and both destination encoders.
