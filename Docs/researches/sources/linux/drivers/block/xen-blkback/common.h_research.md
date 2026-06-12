# Research: sources/linux/drivers/block/xen-blkback/common.h

## Purpose
`common.h` is the shared contract header for the Xen block backend implementation. It defines backend-visible frontend protocol layouts, ring types, per-device and per-ring runtime structures, request-tracking structures, constants for indirect descriptors and segment sizing, and the function prototypes used across the backend compilation units.

## Important APIs and data structures
- `MAX_INDIRECT_SEGMENTS`, `XEN_PAGES_PER_SEGMENT`, `SEGS_PER_INDIRECT_FRAME`, and related macros define the backend’s limits and geometry assumptions for indirect and segmented I/O requests.
- The protocol request structs (`blkif_x86_32_request_*`, `blkif_x86_64_request_*`, and wrapper request unions) describe the wire-format requests used by different frontend ABIs.
- `DEFINE_RING_TYPES(...)` instantiates the Xen shared-ring helper types for common, native, x86_32, and x86_64 block protocols.
- `union blkif_back_rings` is the backend’s protocol-polymorphic handle to the active ring layout.
- `enum blkif_protocol` identifies the negotiated frontend ABI, with `BLKIF_PROTOCOL_DEFAULT` selecting `x86_32` on x86 and `native` elsewhere.
- `struct xen_vbd` captures the host-side virtual block device mapping: guest-visible handle, read-only state, disk type, underlying device identity, open file, cached size, and discard/persistent-grant feature state.
- `struct persistent_gnt`, `struct xen_blkif_ring`, and `struct xen_blkif` define the persistent-grant cache entries, per-ring execution state, and overall backend instance state respectively.
- `struct pending_req` is the central per-request state carrier used by the runtime code in `blkback.c`.

## Control flow
- This header does not execute code directly, but it shapes runtime flow in the implementation files.
- Frontend request parsing depends on the protocol structs and `enum blkif_protocol`.
- Request scheduling and completion depend on `struct xen_blkif_ring`, especially its wait queues, free request list, persistent-grant structures, page cache, and stats fields.
- Device lifetime and barrier/drain behavior depend on `struct xen_blkif`, including its refcount, completion, drain flag, queue array, and buffer-squeeze state.
- I/O execution and async completion depend on `struct pending_req`, which stores segment arrays, mapped grant pages, per-request bios, and grant-unmap callback data.

## Dependencies
- The header depends on Xen public interfaces: grant tables, Xen page helpers, xenbus, and Xen ring/blkif protocol headers under `xen/interface/io/...`.
- It depends on core Linux kernel facilities including `blkdev`, waits, vmalloc/slab allocation, IRQ types, rb-trees, and architecture hypervisor headers.
- The ABI structs here must stay consistent with the frontend-visible Xen block protocol definitions and the `BLKIF_MAX_*` constants supplied by imported Xen headers.

## Integration points
- `blkback.c` consumes nearly all runtime structures and constants from this header.
- `xenbus.c` is also an intended consumer, as shown by the function prototypes for backend initialization, xenbus setup, flush/barrier negotiation, and backend-device lookup.
- The generated ring types are the core integration layer between guest frontend drivers and backend code.
- `struct xen_vbd` bridges Xen frontend metadata to the host block-device/file representation.

## Risks
- This header encodes ABI-sensitive packed structs. Any field layout drift breaks guest/backend compatibility.
- The backend assumes the derived constants for indirect-page and segment calculations are correct for mixed guest and backend page-size combinations; errors would mis-parse indirect requests.
- `struct xen_blkif_ring` and `struct pending_req` are large concurrency-critical state containers. Changes to field meaning or lifetime rules ripple directly into the worker thread, grant-map, and completion code.
- The default protocol choice is architecture-dependent. Incorrect assumptions about frontend behavior on non-x86 or compatibility setups could cause subtle request-decoding bugs.

## Test/build signals
- `DEFINE_RING_TYPES` entries are strong compile-time signals that the backend explicitly supports three request-layout variants plus a common-response view.
- The exported prototypes show the subsystem split: interface setup, xenbus setup, interrupt handling, scheduling, cache cleanup, flush/barrier support, and purge-work callbacks are all expected consumers.
- The constants and struct-array sizes here bound implementation behavior in `blkback.c`, especially maximum indirect segments, ring request capacity per page, and grant-unmap batching.
