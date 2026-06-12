# Research: sources/linux/drivers/net/ethernet/cisco/enic/enic_rq.c

## Purpose
This file implements ENIC receive completion handling and receive-buffer allocation. It decodes ENIC receive CQ entries, converts page-pool pages into GRO SKBs, sets checksum/RSS/VLAN metadata, tracks RX statistics, and services receive completions for NAPI.

## Important APIs/Data Structures
- `enic_rq_alloc_buf()` obtains page-pool pages and posts RQ descriptors.
- `enic_free_rq_buf()` returns posted pages to the page pool during cleanup.
- `enic_rq_cq_service()` walks receive CQ entries up to a NAPI budget.
- Internal decoders handle 16/32/64-byte CQ entries and base `cq_enet_rq_desc` receive metadata.
- Uses `struct enic_rq_stats`, `struct vnic_rq_buf`, `struct vnic_cq`, and page-pool backed fragments.

## Control Flow
Refill posts pages with `enic_queue_rq_desc()`. On CQ service, the code reads the color/type/q/completed-index fields with an `rmb()` after the color byte, then loops until the color matches the CQ's expected color. Each completion advances skipped descriptors until the completed index, decodes packet metadata, drops errored/truncated frames, builds a frag SKB with `napi_get_frags()`, attaches the page, records RX queue/RSS/checksum/VLAN state, submits to GRO, and clears the buffer ownership so it is not returned twice.

## Dependencies
Depends on `cq_enet_desc.h` for CQ metadata bits, `vnic_rq.h` and `vnic_cq.h` for ring traversal, `enic_res.h` for RQ descriptor posting, Linux page pool/NAPI/GRO/SKB/VLAN APIs, and ENIC VXLAN state from `enic.h`.

## Integration Points
Called by the ENIC NAPI poll path to drain receive completions. It coordinates with `vnic_rq_fill()` and cleanup code through `enic_rq_alloc_buf()`/`enic_free_rq_buf()`, and with adaptive interrupt coalescing through `vnic_cq.pkt_size_counter`.

## Risks
CQ color ordering is hardware-sensitive; removing barriers can expose stale descriptors. Error paths must keep page references and `buf->os_buf` ownership correct. VXLAN checksum interpretation depends on firmware patch level and overloaded fields, making regressions easy when descriptor formats change.

## Test/Build Signals
Build requires page-pool, NAPI, VLAN, and CQ descriptor symbols. Runtime signals include RX stats counters for checksum, RSS, VLAN stripping, bad FCS, truncation, page-pool allocation failure, and no-SKB conditions.
