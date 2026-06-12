# Research: sources/linux/net/devlink/rate.c

## Purpose
`rate.c` implements devlink rate objects and their netlink API. It models per-port leaf rate objects and named node rate objects, supports hierarchy through parent pointers, exposes rate attributes over netlink, and calls driver callbacks to apply bandwidth, priority, weight, TC bandwidth, and parent changes.

## Important APIs/Data Structures
- `struct devlink_rate` instances live on `devlink->rate_list`.
- Rate objects have type `DEVLINK_RATE_TYPE_LEAF` or `DEVLINK_RATE_TYPE_NODE`.
- Leaf objects link to `struct devlink_port`; node objects have a string `name`.
- `parent` and `refcnt` model rate hierarchy and prevent deletion of nodes with children.
- `tc_bw[DEVLINK_RATE_TCS_MAX]` stores per-traffic-class bandwidth values.
- Exported APIs include `devlink_rate_is_node()`, `devl_rate_node_create()`, `devl_rate_leaf_create()`, `devl_rate_leaf_destroy()`, `devl_rate_nodes_destroy()`, and `devlink_rates_check()`.
- Netlink handlers include get/dump, set, new, and delete.

## Control Flow
Object lookup chooses a leaf when `DEVLINK_ATTR_PORT_INDEX` is present and a node when `DEVLINK_ATTR_RATE_NODE_NAME` is present. Node names must be non-empty and not purely decimal. Fill logic emits the devlink handle, type, port index or node name, tx share/max, tx priority/weight, optional parent node name, and all TC bandwidth entries.

Set validates that all requested attributes have matching driver ops for leaf or node type. Each requested field is applied by calling the corresponding driver op and then updating the cached devlink object state. Parent changes handle detach, attach, reparent, self-parent rejection, ancestor cycle rejection, and parent refcount updates. TC bandwidth updates require every traffic class to be supplied exactly once.

New creates only named rate nodes through `rate_node_new`, then applies optional attributes via the same set path, initializes refcount, adds the node to the list, and notifies user space. Delete refuses nodes with child references, notifies deletion, calls `rate_node_del`, drops parent refcount, removes the list entry, and frees memory.

Driver-facing creation APIs can create nodes and per-port leaves directly, attach optional parents, insert into the same list, and notify user space. Destroy helpers detach parents and clean up leaves or all nodes.

## Dependencies
- Includes `devl_internal.h`.
- Depends on port lookup from `port.c` for leaf resolution.
- Uses generated nested policy `devlink_dl_rate_tc_bws_nl_policy` to parse TC bandwidth attributes.
- Relies on driver `struct devlink_ops` callbacks for all actual rate configuration changes.
- Uses Generic Netlink, list, refcount, xarray-backed port lookup, and netlink notification helpers.

## Integration Points
- The generated ops table routes `DEVLINK_CMD_RATE_GET`, `SET`, `NEW`, and `DEL` to this file.
- Port registration can create/destroy leaf rate objects through exported APIs.
- Device teardown should call `devl_rate_leaf_destroy()` and `devl_rate_nodes_destroy()` to avoid dangling hierarchy.
- Reload or resource-change paths can call `devlink_rates_check()` to reject operations while rate nodes exist.

## Risks
- Parent hierarchy correctness depends on refcount updates on every attach, detach, delete, and destroy path.
- Node cycle prevention checks ancestors of the target parent; changes here risk loops.
- TC bandwidth netlink set requires all traffic classes and rejects duplicates; partial user updates are intentionally invalid.
- Set paths update cached state only after driver success, but multi-attribute requests are not rolled back if a later attribute fails after earlier ones succeeded.
- `devl_rate_nodes_destroy()` assumes the driver ops needed to unset parents and delete nodes are present.

## Test/Build Signals
- Build signals include generated handler prototype matches and exported symbol availability.
- Netlink tests should cover leaf and node get/dump, unsupported op rejection, parent attach/detach/reparent, self-parent and cycle rejection, node delete with children, duplicate node names, invalid node names, and full TC bandwidth parsing.
- Driver tests should verify cache state matches hardware callback success and that teardown leaves no rate nodes or parent refs.
