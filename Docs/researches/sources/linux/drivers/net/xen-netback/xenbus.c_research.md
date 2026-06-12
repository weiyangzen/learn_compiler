# Research: sources/linux/drivers/net/xen-netback/xenbus.c

## Purpose
This file is the XenStore/xenbus control plane for the Xen network backend. It registers the `vif` backend driver, advertises backend features, creates `xenvif` devices, negotiates frontend capabilities, maps queue rings and event channels, handles xenbus state transitions, and tears everything down on disconnect/remove.

## Important APIs/Data Structures
The exported entry points are `xenvif_xenbus_init` and `xenvif_xenbus_fini`. Internally, `struct backend_info` stores the xenbus device, current backend/frontend states, hotplug script state, and `struct xenvif`. Debug builds add per-interface debugfs files for queue rings and control hash state.

Key functions include `netback_probe`, `netback_remove`, `frontend_changed`, `set_backend_state`, `connect`, `connect_data_rings`, `connect_ctrl_ring`, `read_xenbus_vif_flags`, and watcher helpers for rate limits, multicast control, and hotplug status.

## Control Flow
`netback_probe` allocates backend state, writes feature keys such as SG, GSO, RX-copy, XDP headroom, multicast control, split event channels, multi-queue limits, and control-ring support, transitions to `InitWait`, reads the hotplug script, and creates the netdev via `backend_create_xenvif`. Frontend state changes drive `set_backend_state`, which moves through the allowed backend state graph and calls `connect` or `backend_disconnect` at the right points.

`connect` reads requested queue count, frontend MAC, rate limits, feature flags, optional control ring, and then allocates queue objects. Each queue is initialized, assigned credit settings, and connected by reading either flat XenStore ring keys or `queue-N` hierarchical keys, then calling `xenvif_connect_data`. After all queues connect, debugfs is created, real queue counts are set under RTNL, carrier is enabled, hotplug status is watched, and TX queues are woken.

Disconnect unregisters XenStore watchers, removes debugfs, disconnects data rings, zeros `num_queues` and waits for networking readers, deinitializes queues, frees queue memory, and disconnects the control ring.

## Dependencies
The code depends on xenbus transactions, watches, state transitions, XenStore reads/writes, event-channel/ring information supplied by frontends, Linux netdev RTNL helpers, debugfs/seq_file when enabled, and backend operations from `interface.c`, `netback.c`, `rx.c`, and hash support.

## Integration Points
This is the bridge between Xen toolstack/frontend configuration and the backend data path. Hotplug scripts receive `script` and `vif` environment variables. Frontend features determine `xenvif` netdev offloads, queue counts, XDP headroom, multicast control, split event channels, and rate-limiting. Debugfs integrates with operational tooling by exposing ring indices and allowing a manual `kick`.

## Risks
State-machine correctness is critical because connection and teardown can be driven by frontend state changes, backend removal, hotplug status, or device unregister. Partial queue allocation has multi-stage unwind paths, and `num_queues` must represent only initialized queues during cleanup. XenStore inputs are guest-controlled for queue count and ring/event keys, so range checks and fatal errors protect the backend. Hotplug status defers visible xenbus state changes, which can confuse callers if watchers are leaked. The duplicate comment terminator and repeated fatal message are low-level source issues to keep in mind during maintenance.

## Test/Build Signals
Signals include backend xenbus registration for `vif`, XenStore feature keys appearing under the backend node, successful hotplug uevents with `vif=<name>`, queue ring mapping for both single and multi-queue layouts, split and shared event-channel operation, control-ring optional absence/presence, rate-limit watcher updates, multicast-control watcher updates, debugfs `io_ring_q*` output, and clean disconnect/reconnect after frontend close or backend restart.
