# Research: sources/linux/net/dsa/tag_yt921x.c

## Purpose
This file implements Motorcomm YT921x extended CPU port tagging. It inserts an 8-byte in-frame tag with a YT921x EtherType, VLAN placeholder, priority/code fields, and TX/RX port masks.

## Important APIs/Data Structures
- `YT921X_TAG_LEN` is 8 bytes.
- Bitfields encode RX port valid, RX port, priority, code valid, packet code, and TX port mask.
- `enum yt921x_tag_code` documents known forwarding/copy/unknown unicast and multicast codes.
- `yt921x_netdev_ops` registers `DSA_TAG_PROTO_YT921X`.

## Control Flow
- TX pushes 8 bytes, inserts the tag after source MAC, writes `ETH_P_YT921X`, zeroes VLAN tag word, encodes forwarding code and skb priority, and writes destination port mask with the valid bit.
- RX validates tag length and EtherType, requires RX port valid, maps decoded source port to a user netdev, copies priority to `skb->priority`, interprets code to decide whether hardware forwarding already occurred, strips the tag, and returns the skb.

## Dependencies
- Uses Ethernet helpers and local `tag.h`.
- Depends on DSA port-mask, etype-header movement, source-port lookup, and offload marking helpers.

## Integration Points
- Registered as the YT921x DSA tag protocol.
- Packet code handling controls whether bridge/software forwarding should happen.

## Risks
- Comments state that code definitions are incomplete and some meanings remain unknown.
- Hardware does not distinguish TRAP and COPY for unknown traffic according to the note, so switch-driver action selection is critical.
- Unexpected EtherType, missing port-valid bit, unknown port, or unknown code produces warnings and/or drops.

## Test/Build Signals
- Build signal is the YT921x protocol alias.
- Runtime tests should cover priority propagation, known code handling, unknown code warnings, invalid EtherType, missing port-valid bit, and all source ports.
