# Research: sources/linux/include/xen/interface/io/blkif.h

## Purpose
This header defines the Xen paravirtual block-device request/response ABI, including read/write, flush, barrier, discard, and indirect segment operations over a shared ring.

## Important APIs/Data Structures
Types include `blkif_vdev_t` and `blkif_sector_t`. Operations are `BLKIF_OP_READ`, `BLKIF_OP_WRITE`, `BLKIF_OP_WRITE_BARRIER`, `BLKIF_OP_FLUSH_DISKCACHE`, `BLKIF_OP_DISCARD`, and `BLKIF_OP_INDIRECT`. Request payloads include `blkif_request_segment`, `blkif_request_rw`, `blkif_request_discard`, `blkif_request_other`, `blkif_request_indirect`, and the top-level `blkif_request`. Responses use `struct blkif_response` and status values `BLKIF_RSP_*`. `DEFINE_RING_TYPES(blkif, ...)` creates the block ring types.

## Control Flow
The frontend negotiates optional features through XenStore, grants buffer pages, enqueues requests, advances the request producer, and conditionally notifies. The backend consumes requests, maps grants, performs storage work, enqueues responses with echoed IDs, and conditionally notifies the frontend. Multi-queue mode moves ring-ref/event-channel keys under `queue-N`.

## Dependencies
It includes `xen/interface/io/ring.h` for ring machinery and `xen/interface/grant_table.h` for buffer grants. It has architecture-sensitive padding around `CONFIG_X86_32`.

## Integration Points
It integrates with XenBus/XenStore feature negotiation, event channels, grant-table mappings, and the generic ring macros. Virtual disk flags and Xen major numbers connect the ABI to guest disk enumeration.

## Risks
Packed structs and padding keep cross-architecture layouts stable; changing them breaks ABI. Segment counts must not exceed fixed limits unless indirect operations are negotiated. Discard, barrier, and flush are feature-gated and may still fail at runtime with unsupported status.

## Test/Build Signals
Build signals include packed layout and ring size fitting within a page. Runtime tests should cover basic I/O, multi-segment and indirect I/O, feature negotiation absence/presence, multi-queue setup, and response ID/status handling.
