# Research: sources/linux/net/tipc/net.c

## Purpose
`net.c` manages TIPC network identity for a network namespace: initial node ID/address configuration, finalization into network mode, stop sequencing, generic netlink get/set for network attributes, and legacy-address-format reporting.

## Important APIs/data structures
- `tipc_net_init()` sets node ID and optionally finalizes the node address. It refuses to configure identity twice.
- `tipc_net_finalize()` atomically installs the node address and reinitializes dependent subsystems.
- `tipc_net_finalize_work()` runs finalization from a work item under RTNL.
- `tipc_net_stop()` stops bearers and nodes under RTNL when identity exists.
- `__tipc_nl_add_net()` formats net ID and 128-bit node ID into a `TIPC_NLA_NET` netlink nest.
- `tipc_nl_net_dump()` emits one network record with dump callback state.
- `__tipc_nl_net_set()` parses netlink network attributes and updates net ID, legacy address, or node ID before the node has joined a network.
- `tipc_nl_net_set()` wraps the setter in RTNL.
- `tipc_nl_net_addr_legacy_get()` replies whether legacy address format was used.

## Control flow
Initialization starts with optional node ID storage and optional address finalization. Finalization uses `cmpxchg()` on `tn->node_addr` so only the first caller wins, then sets own address, reinitializes name publications, sockets, and monitor state, and publishes a cluster-scope `TIPC_NODE_STATE` service for the local node.

Netlink set flow requires a nested `TIPC_NLA_NET`, rejects changes after `tipc_own_addr()` is nonzero, validates net ID range, handles legacy 32-bit address by calling `tipc_net_init()`, and handles 128-bit node ID using two u64 attributes. Stop flow holds RTNL and tears down bearers before nodes.

## Dependencies
- `core.h` and `net.h` for per-net state and prototypes.
- `name_distr.h`/`name_table.h` via `tipc_named_reinit()` and `tipc_nametbl_publish()`.
- `subscr.h`, `socket.h`, `node.h`, `bcast.h`, `link.h`, and `monitor.h` for subsystem reinitialization and shutdown.
- `netlink.h` and generic netlink APIs for dump/set/reply.
- RTNL locking for network configuration and bearer/node shutdown.

## Integration points
- Bearer discovery or admin configuration can finalize the TIPC address.
- Name table receives a local `TIPC_NODE_STATE` publication during finalization.
- Socket and monitor subsystems rebase their local state on the final node address.
- Netlink v2 and legacy compat call `tipc_nl_net_dump()`, `tipc_nl_net_set()`, `__tipc_nl_net_set()`, and `tipc_nl_net_addr_legacy_get()`.

## Risks
- Identity is intentionally one-shot. Misordered configuration can make later net ID or node ID changes fail with `-EPERM` or `-1`.
- `tipc_net_finalize()` calls several subsystems after the address becomes visible; partial failure handling is minimal because those functions are void.
- Legacy address mode sets `legacy_addr_format`, which changes name lookup behavior elsewhere.
- Netlink node ID handling requires both u64 halves; missing validation would create partial IDs.

## Test/build signals
- Netlink tests should cover setting net ID, legacy address, 128-bit node ID, duplicate configuration, and set-after-join rejection.
- Integration tests should verify that finalization republishes local names and reinitializes sockets/monitor state.
- Stop tests should check bearer and node teardown order under RTNL.
