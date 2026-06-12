# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_db.c

## Purpose
This file manages HNS RoCE doorbell record memory for userspace and kernel resources. It maps user doorbell pages through `ib_umem` and allocates shared coherent kernel doorbell pages with a small buddy-like bitmap scheme.

## Important APIs/Data Structures
- `hns_roce_db_map_user()` pins/maps a user virtual page and fills `struct hns_roce_db` with DMA and CPU addresses at the requested offset.
- `hns_roce_db_unmap_user()` decrements page references and releases the user page when it becomes unused.
- `hns_roce_alloc_db()` allocates a kernel doorbell record of order 0 or 1 from existing or new `hns_roce_db_pgdir`.
- `hns_roce_free_db()` returns the record and frees the coherent page when fully unused.
- `struct hns_roce_db_pgdir` uses `order0` and `order1` bitmaps to track suballocations inside one coherent page.

## Control Flow
User mapping serializes on `context->page_mutex`, reuses an existing page entry if the virtual page was already pinned, otherwise allocates and pins one page, then stores DMA/virtual pointers plus a page reference in `db`. Kernel allocation serializes on `hr_dev->pgdir_mutex`, searches existing page directories for a free slot, allocates a new coherent page if needed, and records index/order metadata. Freeing coalesces adjacent order-0 entries when possible and destroys an empty page directory.

## Dependencies
The file depends on RDMA `ib_umem_get()`/`ib_umem_release()`, scatterlist DMA helpers, coherent DMA allocation, refcounts, mutexes, and doorbell constants from `hns_roce_device.h`.

## Integration Points
CQ, QP, and SRQ creation paths use these APIs when the device supports record doorbells. Userspace contexts maintain the page list; the HNS device maintains kernel page directories.

## Risks
Reference accounting in user mapping is subtle: new pages start with a reference and are incremented again at `found`, while unmap decrements and conditionally frees. Any caller mismatch leaks pinned pages or releases pages too early. Kernel doorbell order handling assumes only supported order values are passed. Doorbell DMA addresses rely on the umem scatterlist being DMA-mapped as expected by RDMA core.

## Test/Build Signals
Build signals include current RDMA umem structure access and scatterlist helpers. Runtime tests should create/destroy multiple CQs/QPs/SRQs sharing the same user DB page, allocate enough kernel DBs to force new pgdirs, and verify module unload has no pinned-page or coherent-DMA leaks.
