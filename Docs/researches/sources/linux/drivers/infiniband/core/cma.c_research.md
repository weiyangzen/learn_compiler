# Research: sources/linux/drivers/infiniband/core/cma.c

## Purpose

`cma.c` implements the kernel RDMA Connection Manager agent. It creates and destroys `rdma_cm_id` objects, binds addresses and service IDs, resolves addresses and routes, drives InfiniBand CM and iWARP CM connection setup/teardown, manages multicast joins, tracks device removal, and publishes the exported kernel CM API used by RDMA upper-layer protocols.

## Important APIs/Data Structures

- Exported API surface includes `rdma_create_user_id`, `__rdma_create_kernel_id`, `rdma_destroy_id`, `rdma_create_qp`, `rdma_destroy_qp`, `rdma_init_qp_attr`, `rdma_bind_addr`, `rdma_resolve_addr`, `rdma_resolve_route`, `rdma_set_ib_path`, `rdma_listen`, `rdma_connect`, `rdma_connect_locked`, `rdma_connect_ece`, `rdma_accept`, `rdma_accept_ece`, `rdma_reject`, `rdma_disconnect`, `rdma_join_multicast`, `rdma_leave_multicast`, and `rdma_resolve_ib_service`.
- `struct cma_device` wraps an `ib_device`, a completion/refcount pair, per-port default RoCE GID type, per-port default RoCE TOS, and a list of attached CM IDs.
- `struct rdma_id_private` is defined in `cma_priv.h` and is the core state object manipulated here: it embeds the public `rdma_cm_id`, state, locks, CM IDs, QP metadata, multicast list, SA query state, and restrack entry.
- `struct cma_pernet` stores per-network-namespace xarrays for TCP, UDP, IPoIB, and IB port-space bind lists.
- `struct rdma_bind_list` groups listeners/owners by port-space and port number.
- `struct cma_multicast` tracks an IB SA multicast join or RoCE multicast work item plus the caller context and join address.
- `struct cma_work` is the ordered-workqueue carrier used to deliver asynchronous CM events after address, route, service, multicast, and netevent processing.
- `struct cma_hdr` is private data prepended for IP-based IB CM requests so passive-side lookup can reconstruct source/destination addresses.

## Control Flow

Creation starts in `__rdma_create_id`, which allocates `rdma_id_private`, initializes state to `RDMA_CM_IDLE`, sets locks/completions/list heads, binds the net namespace, assigns a random sequence number, and initializes restrack metadata. Destruction goes through `rdma_destroy_id`, `destroy_id_handler_unlock`, and `_destroy_id`, which mark the ID as destroying under `handler_mutex`, cancel in-flight address/route/listen work, remove port and tree registrations, destroy IB or IW CM IDs, leave multicast groups, release the attached device, drop references, free route/service records, release the net namespace, and free the ID.

Binding and listening are guarded by `cma_comp_exch`. `rdma_bind_addr` transitions idle IDs to `RDMA_CM_ADDR_BOUND`, validates AF_INET/AF_INET6/AF_IB, resolves a concrete source address to a device when possible, applies `afonly`, and reserves a port in the per-net xarray. `rdma_listen` transitions to `RDMA_CM_LISTEN`, verifies reuse semantics, and either installs one IB/IW listener on a bound device or creates internal per-device listener IDs for wildcard listening.

Address resolution uses `rdma_resolve_addr`. Any/loopback destinations are resolved locally; AF_IB destinations are resolved by matching cached GIDs and PKEYs; IP destinations call `rdma_resolve_ip` and complete in `addr_handler`. Successful address resolution queues or invokes `RDMA_CM_EVENT_ADDR_RESOLVED`; errors roll the state back to `RDMA_CM_ADDR_BOUND` and report `RDMA_CM_EVENT_ADDR_ERROR`.

Route resolution uses `rdma_resolve_route`. IB SA capable ports issue `ib_sa_path_rec_get` and complete in `cma_query_handler`; RoCE builds a synthetic path record from L2, GID, TOS, MTU, SL, hop limit, and flow-label data; iWARP resolves immediately through queued work. Successful work transitions to `RDMA_CM_ROUTE_RESOLVED` and reports `RDMA_CM_EVENT_ROUTE_RESOLVED`.

Active connection setup starts from `rdma_connect` or `rdma_connect_locked`. RC/UC IB paths create an IB CM ID and send REQ, UD paths send SIDR REQ, and iWARP paths create an IW CM ID, transition QP state, and call `iw_cm_connect`. Passive connection requests arrive in `cma_ib_req_handler` or `iw_conn_req_handler`, which find a listener, create a child `rdma_id_private`, attach the CM ID, acquire a device, and deliver `RDMA_CM_EVENT_CONNECT_REQUEST`. `rdma_accept` replies with IB REP, SIDR REP, or IW accept; CM callbacks translate low-level IB/IW events into RDMA CM events.

Multicast flow starts in `rdma_join_multicast`. IB multicast joins use SA member records and `ib_sa_join_multicast`; RoCE multicast constructs an MGID, may send IGMP for IPv4 UDP encapsulation, builds an AH attribute, and queues a local join event. `rdma_leave_multicast` removes the matching `cma_multicast` and destroys the underlying SA or work resources.

Device and network events are handled through registered netdevice and netevent notifiers. Device removal detaches all IDs from the `cma_device` list, sends `RDMA_CM_EVENT_DEVICE_REMOVAL`, cancels operations, and waits for references. Neighbour updates use `id_table` to find IDs with changed L2 destination addresses and queue unreachable events.

Module initialization creates the ordered workqueue, registers pernet state, SA client, netdevice and netevent notifiers, IB client, and configfs support. Cleanup reverses those registrations.

## Dependencies

- Public RDMA headers: `rdma/rdma_cm.h`, `rdma/rdma_cm_ib.h`, `rdma/rdma_netlink.h`, `rdma/ib.h`, `rdma/ib_cache.h`, `rdma/ib_cm.h`, `rdma/ib_sa.h`, and `rdma/iw_cm.h`.
- Linux networking and namespace APIs: routes, IPv6, TCP, FIB, netdevice notifiers, neighbour events, IGMP, VLAN, xarray, and pernet operations.
- Local RDMA core headers: `core_priv.h`, `cma_priv.h`, and `cma_trace.h`.
- Driver callbacks and RDMA core helpers for QP creation/modification, GID/PKEY cache lookup, SA path/service/multicast queries, IW CM, IB CM, restrack, and address resolution.

## Integration Points

- Registers an `ib_client` named `cma`; `cma_add_one` and `cma_remove_one` attach/detach CMA state for RDMA devices.
- Integrates with configfs through `cma_configfs_init`/`cma_configfs_exit` and exposes getter/setter functions for per-port RoCE defaults.
- Integrates with restrack by creating CM ID resources, naming them, adding them after device acquisition, and deleting them on destruction.
- Integrates with `cma_trace.h` tracepoints for ID attachment, QP creation/destruction, CM sends, callbacks, and device add/remove.
- Uses per-net xarrays so bind/listen port state is isolated by network namespace.
- Uses `rdma_addr` and netevent callbacks to bridge IP routing/neighbour state into RDMA CM reachability decisions.

## Risks

- State transitions rely on a deliberate mix of `handler_mutex` and spinlock protection; missing either side can cause handler/destroy races.
- Wildcard listeners create internal child IDs across all devices, so device add/remove, listener cancellation, and user-visible callbacks must stay synchronized.
- Port reuse, `afonly`, and AF_IB service-ID masking have subtle collision rules that can break compatibility or allow conflicting binds if changed incorrectly.
- RoCE route synthesis depends on netdevice lifetime, VLAN priority mapping, GID type selection, and cached L2 data; stale or missing netdevices produce `-ENODEV` and unreachable events.
- Event handlers may destroy IDs by returning nonzero, so callbacks must not touch an ID after `destroy_id_handler_unlock`.
- Multicast paths differ sharply between IB SA and RoCE workqueue completion; AH attributes must be destroyed on all join-event paths.
- `id_table` is keyed by netdev/IP and used from netevent context; refcounting and queue-work failure handling are critical to avoid use-after-free.

## Test/Build Signals

- Compile coverage depends on `CONFIG_INFINIBAND`, IB CM, IW CM, SA, net namespace, IPv6, configfs, and RoCE-related code paths.
- Build should catch exported symbol prototype mismatches against RDMA headers and tracepoint compile errors from `cma_trace.h`.
- Runtime signals include tracepoints such as `cm_qp_create`, `cm_send_req`, `cm_event_handler`, `cm_event_done`, `cm_add_one`, and `cm_remove_one`.
- Useful validation scenarios: bind/listen with specific and wildcard addresses, address and route resolution for IB/RoCE/iWARP, active/passive RC connection setup, UD SIDR setup, rejection/disconnect, multicast join/leave, device removal during connection, and neighbour MAC change handling.
