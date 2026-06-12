# Research: sources/linux/drivers/infiniband/hw/cxgb4/provider.c

## Purpose
`provider.c` registers the Chelsio cxgb4 iWARP device with the RDMA core and supplies the provider callbacks for ucontext, PD, query, mmap, statistics, sysfs attributes, and iWARP CM integration. It is the RDMA-facing binding layer between `struct ib_device` operations and the cxgb4-specific resource, memory, queue, CQ, QP, SRQ, MR, and CM implementations.

## Important APIs/Data Structures
- Module parameter `fastreg_support` controls whether `IB_DEVICE_MEM_MGT_EXTENSIONS` is advertised.
- `c4iw_alloc_ucontext()` initializes `struct c4iw_ucontext`, creates a user mmap key for the device status page, and returns `struct c4iw_alloc_ucontext_resp`.
- `c4iw_mmap()` consumes `struct c4iw_mm_entry` records from a user context and maps BAR, write-combined BAR, contiguous memory, or coherent non-contiguous DMA memory.
- `c4iw_allocate_pd()` and `c4iw_deallocate_pd()` allocate/free PD IDs from `rdev.resource.pdid_table`.
- `c4iw_query_device()`, `c4iw_query_port()`, and `c4iw_query_gid()` expose Chelsio hardware limits, link details, and Ethernet-derived GIDs.
- `c4iw_dev_ops` wires the RDMA core to cxgb4 callbacks such as `c4iw_create_qp`, `c4iw_post_send`, `c4iw_poll_cq`, `c4iw_fill_res_qp_entry`, and iWARP CM callbacks.
- Sysfs attributes `hw_rev`, `hca_type`, and `board_id` expose adapter and PCI identity.

## Control Flow
Registration enters through `c4iw_register_device()`, derives the node GUID from the first netdev MAC, fills `ibdev` identity and port/vector counts, installs `c4iw_dev_ops`, binds each RDMA port to its netdev with `set_netdevs()`, and calls `ib_register_device()`. User context allocation initializes mmap tracking and optionally provides a status page mapping key; deallocation frees mmap entries and releases the device ucontext. PD allocation reserves an ID, returns it to userspace when requested, and updates stats. Query callbacks fill RDMA-visible caps directly from `rdev.lldi`, firmware version fields, and driver constants.

## Dependencies
The file depends on RDMA core headers, iWARP CM, ib uverbs, Chelsio low-level device information in `c4iw_rdev.lldi`, mmap helpers declared through `iw_cxgb4.h`, and queue/CQ/QP/MR implementations provided by sibling files. It calls lower-layer cxgb4 APIs such as `cxgb4_get_tcp_stats()` and uses Linux VM/DMA helpers for userspace mappings.

## Integration Points
`c4iw_dev_ops` is the central integration point: the RDMA core invokes these methods for verbs, CM, restrack, stats, and mmap operations. `ib_register_device()` publishes the device under a `cxgb4_%d` name. Mmap keys produced here are later consumed by user verbs libraries through `c4iw_mmap()`. Device stats integrate TCP MIB counters from the underlying netdev/adapter into RDMA hardware stats.

## Risks
Mmap correctness depends on one-shot removal of `c4iw_mm_entry` records and accurate `mmap_flag` tagging by producers in other files. Downlevel userspace disables the status page globally via `T4_STATUS_PAGE_DISABLED`, which can affect later contexts. Query limits must remain consistent with queue allocation code; advertising more SGEs, WRs, or fastreg depth than `qp.c` and MR paths support would create user-visible failures. `c4iw_query_gid()` assumes a valid nonzero port and a 6-byte Ethernet address.

## Test/Build Signals
Build coverage comes from compiling the cxgb4 RDMA driver and all callbacks referenced by `c4iw_dev_ops`. Runtime signals include successful `ib_register_device()`, userspace context allocation/mmap tests, `ibv_devinfo`-style device queries, PD allocation/deallocation, sysfs attribute reads, and RDMA statistics reads. Mmap paths should be tested with user QP/CQ/SRQ creation because those paths populate the mmap list consumed here.
