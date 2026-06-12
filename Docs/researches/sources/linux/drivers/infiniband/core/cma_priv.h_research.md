# Research: sources/linux/drivers/infiniband/core/cma_priv.h

## Purpose

`cma_priv.h` defines the private RDMA CMA state machine and the internal `rdma_id_private` object shared between `cma.c`, `cma_configfs.c`, `cma_trace.c`, and `cma_trace.h`. It also declares CMA device reference/configuration helpers and provides configfs stubs when the feature is disabled.

## Important APIs/Data Structures

- `enum rdma_cm_state` enumerates private CM lifecycle states: idle, address query/resolved/bound, route query/resolved, connect, disconnect, listen, device removal, destroying, and IB service address-info query/resolved.
- `struct rdma_id_private` embeds the public `struct rdma_cm_id` and adds bind/listen/device list nodes, multicast tracking, CMA device pointer, state, QP and handler locks, refcount/completion, SA query state, IB/IW CM ID union, QP metadata, TOS/timer/reuse/afonly flags, GID type, restrack entry, and ECE data.
- Configfs declarations are real when `CONFIG_INFINIBAND_ADDR_TRANS_CONFIGFS` is enabled and inline no-ops otherwise.
- Helper declarations include `cma_dev_get`, `cma_dev_put`, `cma_enum_devices_by_ibdev`, per-port default GID/TOS getters and setters, and `cma_get_ib_dev`.

## Control Flow

This header does not execute logic directly, but it shapes the CMA control flow. `cma.c` allocates `rdma_id_private`, advances `state` using `cma_comp_exch`, uses the embedded list nodes to join bind lists, listen lists, device lists, wildcard listener lists, and neighbour lookup tables, and uses `handler_mutex` plus `lock` to serialize callbacks and state changes.

The configfs declarations allow `cma.c` to call initialization and cleanup unconditionally while the header selects real or stub implementations at compile time. The device helper declarations let configfs work with opaque `struct cma_device` references without exposing the full structure.

## Dependencies

- Public RDMA types such as `rdma_cm_id`, `ib_cm_id`, `iw_cm_id`, `ib_sa_query`, `ib_gid_type`, `rdma_restrack_entry`, and `rdma_ucm_ece`.
- Kernel primitives including list nodes, hlist nodes, spinlocks, mutexes, completions, and refcounts through included RDMA/kernel headers.
- `CONFIG_INFINIBAND_ADDR_TRANS_CONFIGFS` controls whether configfs entry points are declared or stubbed.

## Integration Points

- `cma.c` is the primary implementation consumer of `rdma_cm_state` and every field in `rdma_id_private`.
- `cma_trace.h` reads `rdma_id_private` fields such as `res.id`, `tos`, route addresses, and `qp_num` for tracepoint payloads.
- `cma_configfs.c` consumes the opaque `cma_device` helper API to find devices and update per-port defaults.
- Other RDMA core code indirectly interacts with `rdma_id_private` through public `rdma_cm_id` pointers and container conversions inside `cma.c`.

## Risks

- The unioned list nodes have context-dependent meanings; using a node in the wrong state can corrupt unrelated lists.
- State values are part of the internal synchronization contract in `cma.c`; adding states or reordering transitions requires auditing every `cma_comp_exch`, callback, and cancel path.
- Bitfield and flag fields such as `tos_set`, `timeout_set`, `reuseaddr`, and `afonly` influence route/QP behavior and bind semantics.
- The embedded public `rdma_cm_id` must remain first-class while private lifetime is controlled by `refcount` and `comp`; misuse can lead to use-after-free in callbacks.

## Test/Build Signals

- Header build coverage is broad because it is included by CMA implementation, configfs, and tracepoint generation.
- Compile failures usually indicate missing RDMA type declarations, configfs option mismatch, or tracepoint field drift.
- Runtime signals are indirect: state-machine failures appear as invalid `-EINVAL` returns, missing CM events, stuck destroys, or lockdep reports around handler and state locks.
