# Research: sources/linux/net/dsa/tag_sja1105.c

## Purpose
This file implements NXP SJA1105 and SJA1110 DSA taggers. SJA1105 primarily uses VLAN-based tag_8021q plus special handling for link-local management and metadata frames; SJA1110 adds in-band control extensions, trailers, and metadata timestamp frames.

## Important APIs/Data Structures
- `struct sja1105_tagger_private` stores switch-driver tagger data, a spinlock-protected metadata state machine, a buffered timestampable skb, and a deferred TX worker.
- `struct sja1105_meta` stores partial timestamp metadata, destination MAC bytes, source port, and switch ID.
- SJA1110 macros describe TX/RX header bits, trailer position, timestamp IDs, destination ports, and metadata frame size.
- `sja1105_netdev_ops` and `sja1110_netdev_ops` register `DSA_TAG_PROTO_SJA1105` and `DSA_TAG_PROTO_SJA1110`.

## Control Flow
- Connect allocates private state, initializes the metadata lock, starts a per-switch TX worker, and attaches private data.
- SJA1105 TX uses tag_8021q for normal data, imprecise bridge VIDs for offloaded VLAN-unaware bridge traffic, and deferred SPI-installed management routes for link-local traffic.
- SJA1110 TX uses tag_8021q for normal data and in-band control extension headers/trailers for link-local control packets, optionally requesting TX timestamps.
- SJA1105 RX extracts source data from link-local destination MAC bytes, metadata frames, or tag_8021q; it then maps to a user netdev and runs the metadata follow-up state machine.
- SJA1110 RX consumes in-band control extensions, metadata timestamp frames, or trailers, then decodes any remaining tag_8021q VLAN and maps to a user netdev.

## Dependencies
- Uses VLAN helpers, `linux/dsa/sja1105.h`, `linux/dsa/8021q.h`, packing helpers, local `tag.h`, and `tag_8021q.h`.
- Depends on switch-driver callbacks in `sja1105_tagger_data`, including deferred transmit and metadata timestamp handlers.
- Uses phylink-style queue priority mapping, kthread workers, spinlocks, and skb control block metadata.

## Integration Points
- Tag_8021q helpers provide VID generation, RX decode, and bridge/user lookup.
- Deferred TX work calls into switch code for management and timestamp-related packets.
- Metadata and trailer timestamp paths feed timestamp values into skb control blocks or switch-driver handlers.
- Flow dissectors account for the different number and location of tags on management versus data frames.

## Risks
- The SJA1105 metadata pairing state machine depends on strict hardware ordering; unexpected or missing metadata frames cause drops or replacement of buffered skbs.
- Deferred TX returns `NULL` after taking skb references, relying on DSA TX ownership conventions.
- SJA1110 trailer trimming uses byte offsets relative to the MAC header; incorrect padding/trailer position can corrupt skb length.
- VLAN-aware versus VLAN-unaware bridge handling changes TX VID choice and source precision.

## Test/Build Signals
- Build coverage should include both SJA1105 and SJA1110 protocols.
- Runtime tests should cover normal data, VLAN-aware bridge, VLAN-unaware bridge, link-local management, deferred TX, SJA1105 metadata follow-up frames, SJA1110 in-band control, host-only frames, metadata timestamp frames, and flow dissector offsets.
