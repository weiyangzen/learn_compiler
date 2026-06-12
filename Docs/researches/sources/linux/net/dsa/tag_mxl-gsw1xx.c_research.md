# Research: sources/linux/net/dsa/tag_mxl-gsw1xx.c

## Purpose
This file implements the MaxLinear GSW1xx 8-byte special tag protocol. It inserts a tag between source MAC and EtherType to encode destination port map on TX and source port map on RX.

## Important APIs/Data Structures
- `GSW1XX_HEADER_LEN` is 8 bytes.
- Tag word 0 carries `ETH_P_MXLGSW`; word 1 carries TX port map, enable, class/timestamp controls, and learning disable.
- RX source-port information is extracted from `GSW1XX_RX_PORT_MAP`.
- `gsw1xx_netdev_ops` registers `DSA_TAG_PROTO_MXL_GSW1XX`.

## Control Flow
- TX pushes 8 bytes, allocates etype-header space, writes the MaxLinear EtherType, enables port-map mode, disables learning, and stores the DSA destination mask.
- RX validates length and EtherType, extracts source port, maps it to a user netdev, then pulls and strips the special tag.

## Dependencies
- Uses Linux bitops, Ethernet/skbuff helpers, DSA helpers, and local `tag.h`.
- Depends on DSA source lookup and etype-header manipulation helpers.

## Integration Points
- Registered as a tag driver for MaxLinear GSW1xx switch chips.
- DSA user devices receive RX packets after source-port demultiplexing by `dsa_conduit_find_user()`.

## Risks
- Invalid tag and invalid source-port cases are dropped with ratelimited warnings; no recovery is attempted.
- The RX source-port field name is "port map" but is used as a port number, so hardware encoding changes could break lookup.
- Learning is disabled on TX by this tagger.

## Test/Build Signals
- Build signal is successful registration for `DSA_TAG_PROTO_MXL_GSW1XX`.
- Runtime tests should inspect the 8-byte tag, invalid EtherType drops, all source ports, and learning behavior.
