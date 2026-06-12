# Research: sources/linux/drivers/net/ethernet/google/gve/gve_flow_rule.c

## Purpose

This file translates ethtool RX flow-classification requests to and from the driver's admin-queue flow-rule format. It supports querying individual rules, listing rule IDs, adding flow rules, and deleting flow rules for devices that advertise `max_flow_rules`.

## Important APIs and Data Structures

- `gve_fill_ethtool_flow_spec`: converts a queried admin queue rule into `struct ethtool_rx_flow_spec`.
- `gve_generate_flow_rule`: converts an ethtool flow spec into `struct gve_adminq_flow_rule`.
- `gve_get_flow_rule_entry`: returns a single rule at `cmd->fs.location`, using the driver's cached queried rules when possible.
- `gve_get_flow_rule_ids`: pages through rule IDs from the device and fills the userspace-provided location array.
- `gve_add_flow_rule`: allocates an admin rule, translates the ethtool request, and calls `gve_adminq_add_flow_rule`.
- `gve_del_flow_rule`: calls `gve_adminq_del_flow_rule`.
- Flow-type lookup tables map GVE admin flow types to ethtool constants for TCP/UDP/SCTP/AH/ESP over IPv4 and IPv6.

## Control Flow

For rule reads, `gve_get_flow_rule_entry` first rejects devices without flow-rule support. If the local rule cache is unsynced or the requested location is outside the cached range, it asks the device for rules starting at that location and marks the cache synced. It then scans cached entries for the exact location and translates the match into the caller's `ethtool_rx_flow_spec`.

For rule ID listing, `gve_get_flow_rule_ids` repeatedly queries IDs starting at the last returned ID plus one. It copies IDs from the cache into `rule_locs` until the device returns an empty page or the caller-provided rule count would be exceeded.

For rule creation, `gve_add_flow_rule` allocates a zeroed admin rule, validates the target RX queue and flow type, fills keys/masks/action, submits it over the admin queue, frees the temporary allocation, and logs failures. Deletion simply validates feature support and submits the requested location.

## Dependencies

The file includes `gve.h` and `gve_adminq.h`. It depends on Linux ethtool flow spec layouts, IPv6 address layout, `RX_CLS_FLOW_DISC`, flow extension flags, and admin queue query/configuration calls. Queue validation depends on `priv->rx_cfg.num_queues`, and cache storage depends on `priv->flow_rules_cache`.

## Integration Points

`gve_ethtool.c` dispatches `ETHTOOL_SRXCLSRLINS`, `ETHTOOL_SRXCLSRLDEL`, `ETHTOOL_GRXCLSRULE`, and `ETHTOOL_GRXCLSRLALL` into this file. `gve_main.c` allocates and frees the flow-rule caches, resets flow rules during feature disable and resource teardown, and tracks `max_flow_rules`/`num_flow_rules` based on admin queue state.

## Risks

Flow type translation is table-index based; unsupported or out-of-range flow types must be rejected. The add path rejects discard actions and RX queue indices outside configured queues. There is a visible risk in the AH/ESP IPv6 generation case: mask SPI assignment appears inconsistent because `rule->key.spi` is assigned twice and `rule->mask.spi` is not assigned in that branch. The cache is only marked synced after a query and is range checked using the first and last cached entries, so empty or stale caches need careful admin queue behavior. `gve_get_flow_rule_ids` must not overrun userspace capacity and returns `-EMSGSIZE` when `cmd->rule_cnt` is too small.

## Test and Build Signals

Build coverage should catch ethtool/admin structure field drift. Runtime tests should include add/get/delete/list for supported IPv4 and IPv6 TCP/UDP/SCTP/AH/ESP rules, invalid queue cookies, discard requests, unsupported flow extension bits, empty rule tables, pagination over more IDs than one cache page, and behavior when `NETIF_F_NTUPLE` or `max_flow_rules` is absent.
