# Research: sources/linux/include/net/tso.h

## Purpose
This header provides TCP segmentation offload helper state and DMA-mapping utilities for drivers or software paths that segment large skbs into hardware descriptors.

## Important APIs/Data Structures
- `TSO_HEADER_SIZE` reserves a maximum header-copy buffer size.
- `struct tso_t` tracks header length, total length, current skb fragment/page offset, sequence state, and copied header buffer.
- `tso_count_descs()`, `tso_start()`, `tso_build_hdr()`, and `tso_build_data()` drive segmentation.
- `struct tso_dma_map` tracks DMA mappings across skb fragments with cursor state.
- `struct tso_dma_map_completion_state` records completion progress for unmapping.

## Control Flow
TSO users initialize `tso_t` with `tso_start()`, then repeatedly build per-segment headers and data descriptors according to MSS-sized chunks. DMA users initialize a `tso_dma_map`, count descriptors, iterate address/length pairs with `tso_dma_map_next()`, and finally unmap/cleanup after completion state advances.

## Dependencies
The header depends on skbuff layout, TCP/GSO metadata, DMA mapping APIs, device objects, and page/fragment addressing. It expects callers to respect skb head/frags ordering and hardware descriptor limits.

## Integration Points
Network drivers can use these helpers when implementing software-assisted TSO descriptor construction. It integrates with skb GSO metadata, DMA APIs, and TX completion paths.

## Risks
Segment header size must fit `TSO_HEADER_SIZE`. DMA cursor state is easy to misuse across fragmented skbs, partial completions, or error unwinds. Descriptor count mismatches can overflow rings or leave DMA mappings active. Header/data helpers must preserve TCP sequence and checksum semantics.

## Test/Build Signals
Build signal is successful inclusion by drivers using TSO helpers. Runtime tests should cover linear and fragmented skbs, multi-descriptor segments, DMA map/unmap failure paths, partial completion cleanup, and checksums/sequence numbers after segmentation.
