# Research: sources/linux/net/ethtool/rss.c

## Purpose
Implements ethtool netlink support for RSS configuration, including default and per-context RSS tables, hash keys, hash function, input transformation, flow-hash fields, context dump, context creation, deletion, and RSS notifications.

## Important APIs/Data Structures
- `struct rss_req_info` adds `rss_context` to `ethnl_req_info`.
- `struct rss_reply_data` stores RSS table/key sizes, buffers, hash function, input transform, flow hash data, and flags for field availability.
- `ethtool_rxfh_ft_nl2ioctl[]` maps netlink flow attributes to legacy ioctl flow type constants.
- `struct rss_nl_dump_ctx` tracks ifindex and context index for dumps.
- `ethnl_rss_request_ops`, `ethnl_rss_create_policy`, and `ethnl_rss_delete_policy` define command integration.

## Control Flow
GET parses an optional context, prepares flow-hash field data when supported, then either reads the driver's default RSS state with `get_rxfh()` or copies an existing `ethtool_rxfh_context` from `dev->ethtool->rss_ctx`. Allocation stores indir table and key in one buffer, released by `rss_cleanup_data()`. Replies include context id, indir table, key/hash settings when allowed, and nested flow-hash fields.

DUMP iterates netdevs and RSS contexts under RTNL and `netdev_lock_ops()`, emitting context zero first and then xarray contexts.

SET prepares proposed indir/key/hash/input changes, validates table sizes and queue indices, validates symmetric input transform against flow-hash fields, applies flow-field updates, then calls `set_rxfh()` or `modify_rxfh_context()` under `dev->ethtool->rss_lock`. It updates cached context data and default user indir size after successful driver operations.

CREATE allocates an `ethtool_rxfh_context`, reserves or inserts a context id in the xarray, calls the driver's `create_rxfh_context()`, populates cached defaults, replies with the created config, and multicasts a create notification using the same skb. DELETE checks context busy state, calls the driver's removal hook, erases the xarray entry, frees it, and sends delete notification.

## Dependencies
- `net/netdev_lock.h` for netdev operation locking.
- Etthool ops: `get_rxfh`, `set_rxfh`, `create_rxfh_context`, `modify_rxfh_context`, `remove_rxfh_context`, `get_rxfh_fields`, and `set_rxfh_fields`.
- `dev->ethtool->rss_lock`, `rss_ctx` xarray, and default RSS user-size cache.
- RX queue count helper `ethtool_get_rx_ring_count()` and RSS helpers such as `ethtool_rxfh_indir_default()`.

## Integration Points
- Main GET/SET path is registered via `ethnl_rss_request_ops`; create/delete are standalone doit handlers.
- `ethtool_rss_notify()` lets other netdev code emit RSS notifications or delete notifications.
- Per-context behavior depends on driver flags `rxfh_per_ctx_key`, `rxfh_per_ctx_fields`, `supported_input_xfrm`, and `rxfh_max_num_contexts`.

## Risks
- Multiple locks are involved: RTNL, netdev ops lock, and `rss_lock`; ordering must remain consistent to avoid deadlock.
- RSS context xarray entries are visible before driver create succeeds and must be erased on all failures.
- `rss_set_prep_indir()` compares `data->indir_size` bytes instead of `data->indir_size * sizeof(u32)` when detecting modification, which is a subtle maintenance risk visible in this source.
- Symmetric transform validation can reject configurations if drivers do not report flow-hash fields even when hardware could support the transform.

## Test/Build Signals
- Compile coverage comes from ethtool netlink builds with RSS support.
- Runtime extack covers unsupported context fields, transform masks, table-size mismatch, queue out-of-range, and symmetric-hash conflicts.
- No file-local KUnit test is listed.
