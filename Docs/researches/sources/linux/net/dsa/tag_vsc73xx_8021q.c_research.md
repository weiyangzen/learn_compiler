# Research: sources/linux/net/dsa/tag_vsc73xx_8021q.c

## Purpose
This file implements the VSC73XX VLAN-based DSA tagger using the shared tag_8021q format. It supports standalone source-port VIDs and imprecise bridge VIDs for VLAN-unaware offloaded bridge forwarding.

## Important APIs/Data Structures
- `vsc73xx_xmit()` builds a tag_8021q VLAN TCI using queue-derived PCP and either standalone VID or bridge VID.
- `vsc73xx_rcv()` decodes source port, switch ID, VBID, and original VID via `dsa_8021q_rcv()`.
- `vsc73xx_8021q_netdev_ops` registers `DSA_TAG_PROTO_VSC73XX_8021Q`.

## Control Flow
- TX checks `skb->offload_fwd_mark`; VLAN-aware bridge traffic is returned unchanged, while VLAN-unaware bridge traffic uses the bridge VID. Normal traffic uses the standalone VID.
- TX inserts the VLAN tag through `dsa_8021q_xmit()`.
- RX decodes tag_8021q metadata, resolves the user netdev through `dsa_tag_8021q_find_user()`, warns on lookup failure, and marks the packet as hardware-forwarded.

## Dependencies
- Depends on `linux/dsa/8021q.h`, local `tag.h`, and `tag_8021q.h`.
- Uses bridge VLAN state helpers and DSA bridge number helpers.

## Integration Points
- Registered for VSC73XX switch drivers as a VLAN-based protocol.
- Shares the common tag_8021q bridge/user lookup path, including VBID fallback.

## Risks
- Returning VLAN-aware bridge offloaded skbs unchanged relies on the surrounding bridge/hardware VLAN model.
- VBID fallback is imprecise by design and depends on bridge state and STP state in the shared helper.
- Conduit promiscuous mode is requested, expanding RX exposure to filtering errors elsewhere.

## Test/Build Signals
- Build signal is the VSC73XX 802.1Q tag protocol alias.
- Runtime tests should cover standalone TX/RX, VLAN-unaware bridge offload, VLAN-aware bridge pass-through, VBID lookup, and source lookup failure warnings.
