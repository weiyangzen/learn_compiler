# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_alloc.c

## Purpose
This file provides common DMA buffer allocation helpers and cleanup of driver ID/bitmap tables. It is used by HNS RoCE resource code that needs page-addressable coherent memory or DMA address lists for kernel and userspace memory.

## Important APIs/Data Structures
- `hns_roce_buf_alloc()` allocates a `struct hns_roce_buf` composed of one or more coherent DMA trunks.
- `hns_roce_buf_free()` releases the coherent trunks and wrapper.
- `hns_roce_get_kmem_bufs()` emits DMA addresses for pages inside a kernel `hns_roce_buf`.
- `hns_roce_get_umem_bufs()` emits DMA block addresses from an `ib_umem`.
- `hns_roce_cleanup_bitmap()` destroys IDA/xarray resources for UAR, PD, MR, CQ, QP, SRQ, and XRCD tables according to capabilities.

## Control Flow
Buffer allocation validates that the requested page shift is at least the hardware minimum, chooses `GFP_KERNEL` or `GFP_ATOMIC`, computes trunk size from direct or paged mode, then allocates coherent chunks. If `HNS_ROCE_BUF_NOFAIL` is set, a partial allocation is acceptable as long as at least one trunk exists; otherwise all trunks must be allocated. Address-list helpers walk either the trunk list or RDMA umem DMA blocks and stop when the requested buffer count is reached.

## Dependencies
The file depends on `hns_roce_device.h` for buffer structures, flags, hardware page constants, and table members. It uses kernel coherent DMA APIs, IDA/xarray cleanup APIs, and RDMA umem iteration from `rdma/iter.h`.

## Integration Points
The buffer helpers feed MTR/HEM setup, CQ/QP/SRQ buffers, and other hardware-addressed memory. `hns_roce_cleanup_bitmap()` is part of global device teardown and must run after users of the corresponding ID spaces have stopped.

## Risks
`HNS_ROCE_BUF_NOFAIL` can return a buffer smaller than requested, so callers must honor `buf->npages` rather than assuming full size. `hns_roce_get_kmem_bufs()` rejects page shifts larger than trunk shift; callers that compute shifts incorrectly receive `-EINVAL`. Cleanup ordering is important because destroying IDAs or xarrays while resources still exist can corrupt later teardown.

## Test/Build Signals
Build coverage validates current RDMA umem iteration APIs. Runtime signals include successful allocation/free under direct, paged, atomic, and partial-allocation modes, correct DMA address enumeration, and clean device unload with no IDA/xarray leaks.
