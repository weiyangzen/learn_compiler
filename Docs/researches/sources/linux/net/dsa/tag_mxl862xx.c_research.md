# Research: sources/linux/net/dsa/tag_mxl862xx.c

## Purpose
This file implements the MaxLinear MxL862xx 8-byte special tag protocol. It encodes CPU port and target sub-interface information on TX and decodes source ingress/egress port data on RX.

## Important APIs/Data Structures
- `MXL862_HEADER_LEN` is 8 bytes.
- `MXL862_SUBIF_ID` encodes target port sub-interface relative to the CPU port.
- `MXL862_IGP_EGP` encodes CPU/source port fields in tag word 3.
- `mxl862_netdev_ops` registers `DSA_TAG_PROTO_MXL862`.

## Control Flow
- TX obtains the user DSA port and its CPU port, computes `sub_interface = dp->index + 16 - cpu_port`, inserts the special tag after source MAC, writes `ETH_P_MXLGSW`, sub-interface ID, and CPU port.
- RX validates tag length and marker EtherType, extracts source port from word 3, maps to a user device, marks non-link-local traffic as hardware-forwarded, and strips the tag.

## Dependencies
- Uses Linux bitops, Ethernet/skbuff helpers, DSA core helpers, and local `tag.h`.
- Depends on `dsa_user_to_port()`, CPU port metadata, and `dsa_conduit_find_user()`.

## Integration Points
- Registered through the DSA tag driver registry for MxL862xx switch drivers.
- The link-local check affects bridge/offload behavior by avoiding forwarding marks on control traffic.

## Risks
- The sub-interface calculation embeds a topology convention involving CPU port index; incorrect CPU port metadata breaks TX targeting.
- RX source-port decoding depends on the same `MXL862_IGP_EGP` field used for CPU port in TX.
- Invalid marker or source port drops packets after ratelimited warnings.

## Test/Build Signals
- Build signal is `DSA_TAG_PROTO_MXL862` alias generation.
- Runtime tests should cover different CPU port indices, user port mappings, link-local frames, invalid marker tags, and all source ports.
