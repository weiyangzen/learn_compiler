# Research: sources/linux/net/core/tso.c

## Purpose

`tso.c` provides generic TCP/UDP segmentation offload helpers. It builds per-segment headers and payload iterators for GSO skbs, and it provides DMA mapping helpers that expose the GSO payload as either one contiguous IOVA-backed range or per-region fallback mappings.

## Important APIs/Data Structures

Exported APIs include `tso_start`, `tso_build_hdr`, `tso_build_data`, `tso_dma_map_init`, `tso_dma_map_cleanup`, `tso_dma_map_count`, and `tso_dma_map_next`.

`struct tso_t` tracks transport header length, IPv4 id, TCP sequence, IPv6 state, current data pointer, current data size, and fragment index. `struct tso_dma_map` tracks the device, skb, header length, total payload length, linear and fragment DMA mappings, iterator offset/index, IOVA state, and per-fragment metadata. The code uses skb fragment helpers, `dma_iova_*`, `dma_map_phys`, `dma_unmap_phys`, and protocol header structures.

## Control Flow

`tso_start` initializes a `tso_t` from the skb: it determines TCP or UDP transport length, captures IP id and TCP sequence, records IPv6 status, and positions the payload iterator at the first linear payload byte or first fragment. `tso_build_hdr` copies original headers into a caller buffer, updates IPv4 total length/id or IPv6 payload length, writes TCP sequence for TCP, clears PSH/FIN/RST on non-final TCP segments, or updates UDP length for UDP segmentation. `tso_build_data` advances sequence and payload iterators after a segment consumes bytes.

DMA mapping starts with `tso_dma_map_init`, which calculates linear payload, total payload, initializes map state, and tries the IOVA path through `tso_dma_iova_try`. If IOVA allocation/link/sync fails, the function falls back to mapping the linear payload and each skb fragment individually with `dma_map_phys`; partial fallback failures clean up with `tso_dma_map_cleanup`.

Descriptor planning uses `tso_dma_map_count`, which returns one descriptor for IOVA or counts fallback region crossings without advancing. `tso_dma_map_next` yields and advances the next DMA chunk for the current segment; on IOVA it emits one contiguous range, while fallback mode walks the linear region and fragment array.

## Dependencies

The file depends on skb GSO metadata, TCP/UDP/IP/IPv6 headers, VLAN protocol detection, skb fragment physical addresses, unaligned big-endian writes, and DMA mapping/IOMMU IOVA APIs. Callers are expected to supply valid GSO skbs and segment sizes consistent with the skb payload.

## Integration Points

Network drivers can use the header/data helpers to perform software-assisted segmentation. Drivers with DMA needs can use the DMA map helpers to pre-map payload data and then request descriptor counts or chunks per emitted segment. The helpers preserve a single cleanup point through `tso_dma_map_cleanup`.

## Risks

Risks include off-by-one header/payload length errors, incorrect TCP flag handling for final versus non-final segments, IPv4 id sequencing mistakes, and iterator bugs at linear/fragment boundaries. DMA risks include leaking partial mappings, using IOVA cleanup on fallback mappings or vice versa, and reporting incorrect `mapping_len` to drivers. The fallback path assumes fragment count and lengths remain stable for the mapped skb.

## Test/Build Signals

Runtime signals include correct segment headers for IPv4, IPv6, TCP, and UDP GSO; payload iterator advancement across linear data and fragments; DMA cleanup after simulated mapping failures; `tso_dma_map_count` matching actual `tso_dma_map_next` chunks; and no DMA mapping leaks on both IOVA and fallback paths.
