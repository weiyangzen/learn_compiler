# Research: sources/linux/drivers/infiniband/core/frmr_pools.h

## Purpose

`frmr_pools.h` is the private core header for FRMR pooling. It defines the in-kernel queue and pool structures used by `frmr_pools.c` and declares configuration helpers not exposed as part of the broader public verbs surface in this file.

## Important APIs/Data Structures

- `NUM_HANDLES_PER_PAGE` computes how many u32 FRMR handles fit in a page after the `list_head`.
- `struct frmr_handles_page` stores one list node plus a fixed array of handles.
- `struct frmr_queue` stores a list of handle pages, the number of pages, and `ci`, the current logical handle index across all pages.
- `struct ib_frmr_pool` is a single key-specific pool with rbtree linkage, `ib_frmr_key`, spinlock, regular and inactive queues, delayed aging work, owning device pointer, and usage counters.
- `struct ib_frmr_pools` is the per-device pool collection with an rbtree root, r/w lock, provider operation table, aging workqueue, and aging period.
- Declared helpers are `ib_frmr_pools_set_pinned()` and `ib_frmr_pools_set_aging_period()`.

## Control Flow

The header itself has no executable control flow, but it shapes the implementation. Handles enter and leave `frmr_queue` pages through the implementation's push/pop helpers. Each `ib_frmr_pool` owns two queues so aging can move newly idle handles into an inactive generation and destroy handles that remain unused long enough. The containing `ib_frmr_pools` rbtree allows lookup by normalized key and centralizes delayed aging scheduling.

## Dependencies

The header includes public RDMA FRMR definitions from `<rdma/frmr_pools.h>`, rbtree and spinlock type declarations, basic Linux integer types, page size definitions, and workqueue types.

## Integration Points

- Included by `frmr_pools.c` to access the private queue and pool layout.
- Relies on `struct ib_device`, `struct ib_frmr_key`, and `struct ib_frmr_pool_ops` definitions supplied by RDMA headers.
- The delayed work field ties each pool to the workqueue created by the per-device `ib_frmr_pools` object.

## Risks

- `NUM_HANDLES_PER_PAGE` depends on `PAGE_SIZE` and `struct list_head`; changing page layout or handle type affects queue capacity.
- Queue fields are raw counters and lists; correctness depends on callers holding the pool spinlock when mutating them.
- The header exposes mutable structures rather than opaque types inside the core, so implementation changes must keep all users synchronized.

## Test/Build Signals

- Build success verifies that the private structures are consistent with both Linux type headers and public RDMA FRMR declarations.
- Runtime validation mostly comes from `frmr_pools.c` tests: queue page growth/shrink, aging, pinned counts, and rbtree lookup behavior.
