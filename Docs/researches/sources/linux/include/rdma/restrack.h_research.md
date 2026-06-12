# Research: sources/linux/include/rdma/restrack.h

## Purpose
`restrack.h` defines RDMA resource tracking metadata and helper APIs used to expose RDMA objects through nldev/netlink and to manage safe lookup/lifetime of tracked resources.

## Important APIs/Data Structures
`enum rdma_restrack_type` classifies tracked resources: PD, CQ, QP, CM_ID, MR, CTX, counter, SRQ, DMA handle, and the maximum sentinel. `struct rdma_restrack_entry` stores validity, opt-out tracking state, a `kref`, completion, owner task or kernel owner name, resource type, user/kernel ownership, and an exposed ID.

Public APIs include `rdma_restrack_count()`, `rdma_restrack_get()`, `rdma_restrack_put()`, `rdma_restrack_get_byid()`, `rdma_is_kernel_res()`, `rdma_restrack_no_track()`, and `rdma_restrack_is_tracked()`. Netlink formatting helpers include `rdma_nl_put_driver_u32()`, `rdma_nl_put_driver_u32_hex()`, `rdma_nl_put_driver_u64()`, `rdma_nl_put_driver_u64_hex()`, `rdma_nl_put_driver_string()`, and `rdma_nl_stat_hwcounter_entry()`.

## Control Flow
Objects that participate in resource tracking embed or associate a `rdma_restrack_entry`. Creation code initializes the entry and adds it to the tracking database unless `no_track` is set. Query paths count or locate entries by device/type/id, then use `rdma_restrack_get()`/`put()` to protect access while netlink details are assembled.

## Dependencies
The header depends on kernel `kref`, `completion`, scheduler task ownership, xarray marking, and RDMA nldev UAPI definitions. It forward declares `struct ib_device` and `struct sk_buff` to keep the interface usable by RDMA core and drivers.

## Integration Points
The tracking entry is a common field for RDMA core objects that are visible to userspace diagnostics. Driver-specific details are signaled by the `RESTRACK_DD` xarray mark and formatted through the netlink helper functions. The user/kernel distinction integrates with process ownership reporting and kernel-created object labeling.

## Risks
Skipping tracking with `rdma_restrack_no_track()` hides resources from diagnostics and is explicitly called out as unusual. Invalid lifetime handling around `rdma_restrack_get()`/`put()` can race object destruction. Incorrect owner fields can misattribute resources, and netlink helper misuse can produce incomplete or malformed diagnostic output.

## Test/Build Signals
Build coverage comes from RDMA objects embedding `rdma_restrack_entry` and netlink code using the helper prototypes. Runtime signals include correct nldev resource counts, lookup-by-id behavior, refcount release completion, driver detail emission, and absence of stale resources after object teardown.
