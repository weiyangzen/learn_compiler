# Research: sources/linux/drivers/infiniband/core/restrack.c

## Purpose

`restrack.c` implements RDMA resource tracking. It assigns ids to resources, stores them per device and resource type in XArrays, tracks whether resources belong to userspace or kernel callers, and provides reference-safe lookup/count/delete operations for diagnostics and netlink reporting.

## Important APIs/Data Structures

- `struct rdma_restrack_root` is the per-device, per-type root containing an XArray and cyclic next-id cursor.
- `struct rdma_restrack_entry` is embedded in tracked RDMA objects such as PDs, CQs, QPs, MRs, ucontexts, CM IDs, counters, SRQs, and DMA handles.
- `rdma_restrack_init()` and `rdma_restrack_clean()` allocate and destroy the per-device root array.
- `rdma_restrack_new()`, `rdma_restrack_add()`, and `rdma_restrack_del()` initialize, publish, and remove entries.
- `rdma_restrack_get_byid()`, `rdma_restrack_get()`, `rdma_restrack_put()`, and `rdma_restrack_count()` provide reference and query operations.
- `rdma_restrack_set_name()` and `rdma_restrack_parent_name()` annotate resources with task or kernel owner information.

## Control Flow

Device initialization allocates one `rdma_restrack_root` per `RDMA_RESTRACK_*` type and initializes each XArray. New resources call `rdma_restrack_new()` to initialize kref/completion/type, then `rdma_restrack_add()` to determine the owning `ib_device`, choose a type-specific id, and insert into the XArray unless `no_track` is set.

QPs and counters have special id rules: QPs use hardware QP number plus port bits for SMI/GSI, and counters use their existing counter id. Other resources use cyclic XArray allocation. Deletion erases from the XArray, marks invalid, drops the restrack reference, and waits for completion so concurrent lookups finish before final teardown.

## Dependencies

- RDMA object definitions from `<rdma/ib_verbs.h>`, `<rdma/rdma_cm.h>`, `<rdma/restrack.h>`, and `<rdma/rdma_counter.h>`.
- Kernel XArray, kref, completion, task reference, and pid namespace support.
- `cma_priv.h` for private CM ID container lookup.

## Integration Points

Provider and core object creation paths embed and publish `rdma_restrack_entry` instances. Netlink/resource dump code can count or lookup resources by id. Ucontext teardown and object destruction paths rely on `rdma_restrack_del()` to release task references and synchronize final removal.

## Risks

- `res_to_dev()` must stay in sync with all supported `RDMA_RESTRACK_*` types or resources will not be tracked.
- QP id composition assumes QP number fits 24 bits and port fits 8 bits; violations only warn.
- `no_track` resources still become `valid`, so deletion must correctly handle owner/task cleanup without XArray removal.
- Deletion waits for kref completion, so leaked references can stall teardown.
- Driver-defined QP types are marked `RESTRACK_DD` and can be hidden from default counts; reporting behavior depends on `show_details`.

## Test/Build Signals

- Build signals include exported symbols resolving for resource-management users.
- Runtime signals include empty XArrays at `rdma_restrack_clean()` and absence of `WARN_ON(!xa_empty())`.
- Resource dump tests should validate counts with and without driver-detail filtering.
- Create/destroy stress tests should exercise concurrent `rdma_restrack_get_byid()` versus `rdma_restrack_del()`.
