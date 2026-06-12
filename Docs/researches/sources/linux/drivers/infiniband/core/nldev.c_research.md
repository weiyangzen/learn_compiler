# Research: sources/linux/drivers/infiniband/core/nldev.c

## Purpose
`nldev.c` implements the RDMA NLDEV generic netlink-like command set on top of RDMA netlink. It reports and mutates RDMA devices, ports, resources, counters, link objects, character devices, system settings, monitor events, and FRMR pool state.

## Important APIs/Data Structures
- The large `nldev_policy[]` defines validation rules for all `RDMA_NLDEV_ATTR_*` attributes consumed or emitted by this file.
- Exported driver-stat helpers are `rdma_nl_put_driver_string()`, `rdma_nl_put_driver_u32()`, `rdma_nl_put_driver_u32_hex()`, `rdma_nl_put_driver_u64()`, and `rdma_nl_put_driver_u64_hex()`.
- `rdma_nl_get_privileged_qkey()` exposes the module-wide `privileged_qkey` setting.
- `rdma_link_register()` and `rdma_link_unregister()` maintain dynamic RDMA link operation providers for commands such as NEWLINK.
- `rdma_nl_notify_event()` emits monitor multicast notifications for device register/unregister/rename and netdev attach/detach/rename events.
- `nldev_cb_table[]` maps `RDMA_NLDEV_CMD_*` operations to doit/dump callbacks and admin-permission flags.

## Control Flow
- `nldev_init()` registers `nldev_cb_table` with the common RDMA netlink dispatcher; `nldev_exit()` unregisters it.
- Device GET/SET paths parse attributes, look up devices by net namespace and device index, fill device information, rename devices, move devices to net namespaces, or toggle CQ DIM.
- Port GET paths validate `RDMA_NLDEV_ATTR_PORT_INDEX`, query `ib_query_port()`, report IB-specific LID/capability/subnet fields when applicable, and include associated netdev data only when it belongs to the requesting net namespace.
- Resource summary and detail paths use RDMA restrack roots. `res_get_common_doit()` fetches a specific resource by id; `res_get_common_dumpit()` iterates xarrays, filters driver-detail entries unless requested, and calls resource-specific fill helpers for QP, CM ID, CQ, MR, PD, CTX, SRQ, and counters.
- Link commands use registered `rdma_link_ops` to create dynamic RDMA devices from netdevs and to delete devices that advertise `IBK_ALLOW_USER_UNREG`.
- System commands report and set global RDMA netns mode and privileged-QKey mode.
- Counter commands bind/unbind QP counters, set automatic modes, toggle optional hardware counters, report default hardware counters, report per-resource stats, and expose dynamic counter status.
- Sub-device commands create or delete child RDMA devices under a parent.
- FRMR pool commands dump pools and update aging/pinned-handle settings using nested FRMR key attributes.
- Monitor events build a NLDEV monitor message, fill event-specific device/netdev attributes, add `RDMA_NLDEV_ATTR_EVENT_TYPE`, and multicast to `RDMA_NL_GROUP_NOTIFY`.

## Dependencies
- Depends on RDMA core device lookup, net namespace handling, restrack, counters, CMA resource data, uverbs client information, FRMR pool APIs, and RDMA netlink send helpers.
- Uses Linux netlink attribute parsing, skb construction, xarray locking, rb-tree iteration, mutexes, rwsems, pid namespace helpers, and netdev references.
- Integrates with `core_priv.h`, `cma_priv.h`, `restrack.h`, `uverbs.h`, and `frmr_pools.h`.

## Integration Points
- User space tools such as `rdma` consume these commands through the RDMA netlink family.
- Device drivers can contribute driver-specific resource details through restrack fill callbacks and helper functions that write named driver attributes.
- Dynamic link providers register `rdma_link_ops` so NLDEV NEWLINK/DELLINK can create or remove software RDMA links.
- RDMA core event paths call `rdma_nl_notify_event()` to feed monitor subscribers.
- FRMR pool management integrates with `device->frmr_pools` and the FRMR pool helper layer.

## Risks
- Netlink ABI stability is critical: attribute types, nesting, command ids, and permission flags must remain compatible with user-space tools.
- Resource dumps iterate live restrack xarrays; correct reference acquisition, xarray locking, and `-EAGAIN`/`-EMSGSIZE` handling are necessary to avoid use-after-free or broken multipart dumps.
- Raw resource commands are admin-only; missing `RDMA_NL_ADMIN_PERM` would expose privileged state.
- Namespace filtering must stay consistent, especially for device lookup and associated netdev reporting.
- `privileged_qkey` is global state controlled through NLDEV system settings; changes affect non-privileged QKey behavior elsewhere in RDMA core.
- FRMR pool nested key parsing rejects kernel vendor keys from user input; relaxing that would expose internal identifiers.

## Test/Build Signals
- Build coverage should include RDMA netlink, restrack, counters, uverbs, CMA, and FRMR pool code.
- ABI tests should exercise every command in `nldev_cb_table`, including dump and doit variants, malformed attributes, missing device/port ids, and admin permission failures.
- Runtime tests should cover device/port listing, resource dump pagination, raw resource admin checks, stat bind/unbind, hardware counter toggling, dynamic link creation/deletion, system setting changes, monitor multicast delivery, and FRMR pool dump/set commands.
