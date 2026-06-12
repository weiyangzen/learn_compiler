# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_fs_ethtool.c

## Purpose

`en_fs_ethtool.c` implements ethtool RX flow classification and RSS hash-field controls for mlx5e. It converts `ethtool_rx_flow_spec` and `ethtool_rxfh_fields` requests into mlx5 flow table matches, drop or TIR forwarding actions, per-rule RSS references, and queryable rule lists. It is the RXNFC-specific steering layer attached to the flow-steering object from `en_fs.c` and exposed through callbacks in `en_ethtool.c`.

## Important APIs and Data Structures

- `struct mlx5e_ethtool_steering`: owns arrays of L3/L4 and L2 ethtool flow tables, an ordered rule list, and total rule count.
- `struct mlx5e_ethtool_table`: tracks one mlx5 flow table and the number of ethtool rules using it; the table is destroyed when the count drops to zero.
- `struct mlx5e_ethtool_rule`: stores the original `ethtool_rx_flow_spec`, the installed `mlx5_flow_handle`, the backing ethtool table, and an optional `struct mlx5e_rss *` reference for FLOW_RSS rules.
- Public lifecycle APIs: `mlx5e_ethtool_alloc`, `mlx5e_ethtool_free`, `mlx5e_ethtool_init_steering`, and `mlx5e_ethtool_cleanup_steering`.
- Public ethtool helpers: `mlx5e_ethtool_set_rxnfc`, `mlx5e_ethtool_get_rxnfc`, `mlx5e_ethtool_set_rxfh_fields`, and `mlx5e_ethtool_get_rxfh_fields`.

## Control Flow

Allocation is split from initialization. `mlx5e_ethtool_alloc()` allocates the steering container, while `mlx5e_ethtool_init_steering()` initializes its rule list when the base flow-steering tables are created. Cleanup walks all installed rules and deletes each rule, releases RSS references, updates table refcounts, and destroys unused flow tables.

Rule insertion starts through `mlx5e_ethtool_set_rxnfc()` with `ETHTOOL_SRXCLSRLINS`. `mlx5e_ethtool_flow_replace()` validates the flow, selects or creates an mlx5 flow table based on flow type and tuple count, replaces an existing rule at the same location if present, saves the flow spec, builds a hardware match spec, obtains either a direct TIR or an RSS TIR, and installs the mlx5 rule. Rule deletion uses `ETHTOOL_SRXCLSRLDEL`, locates the rule by location, removes the hardware rule, drops the RSS reference, unlinks it from the ordered list, decrements counters, and maybe destroys the backing flow table.

Flow-table selection uses separate priorities for L3/L4 and L2 rules. L3/L4 flow types use up to seven tables and L2 uses up to four. Within those families, the priority is derived from the number of matched tuples so more specific rules are placed in a higher-priority table. Tables are created lazily in the `MLX5_FLOW_NAMESPACE_ETHTOOL` namespace with auto-grouping and a size capped by device capability and `MLX5E_ETHTOOL_NUM_ENTRIES`.

Match construction parses supported flow types into mlx5 outer-header match criteria and values. IPv4, IPv6, TCP, UDP, IP user, IPv6 user, and Ethernet flows set ethertype, IP addresses, protocol, ports, and MAC fields as appropriate. `FLOW_EXT` can add VLAN VID matching, and `FLOW_MAC_EXT` can add destination MAC matching. Masks are applied before values are written so hardware sees masked values.

Destination selection depends on `ring_cookie`. `RX_CLS_FLOW_DISC` produces a drop action. Normal rules forward to a direct TIR for the selected channel. FLOW_RSS rules look up the requested RSS context, map the flow type to an mlx5 traffic type, obtain an RSS TIR for that traffic type, and retain an RSS reference until the rule is removed.

Query paths implement rule count, single-rule lookup, and all-rule location listing. The returned flow spec is the saved ethtool spec, and RSS rules return the RSS context index by mapping the retained RSS pointer back through RX resources.

RSS hash-field controls map ethtool hash selectors to mlx5 RSS hash field bits. Only TCP/UDP IPv4 and IPv6 flows support setting fields, and only source/destination IP plus source/destination L4 ports are accepted.

## Dependencies

- mlx5 flow steering APIs for namespaces, auto-grouped flow tables, flow rules, flow actions, destinations, match specs, and flow-table capabilities.
- mlx5e flow steering accessors from `en_fs.c`, especially `mlx5e_fs_get_ethtool()`.
- mlx5e RX resources and RSS APIs: direct TIR lookup, RSS context lookup, RSS index lookup, RSS TIR acquisition, RSS refcounting, and per-traffic-type hash field get/set.
- Linux ethtool RXNFC/RXFH data structures and flow type constants: `ethtool_rx_flow_spec`, `ethtool_rxnfc`, `ethtool_rxfh_fields`, `FLOW_EXT`, `FLOW_MAC_EXT`, `FLOW_RSS`, `RX_CLS_FLOW_DISC`, and `RXH_*`.
- Network header structures and helpers for IPv4, IPv6, Ethernet, VLAN, TCP/UDP ports, byte order conversion, and address/mask checks.

## Integration Points

- `en_ethtool.c` calls `mlx5e_ethtool_set_rxnfc()` and `mlx5e_ethtool_get_rxnfc()` from the netdev ethtool callbacks, and calls `mlx5e_ethtool_set_rxfh_fields()` / `mlx5e_ethtool_get_rxfh_fields()` for RXFH field controls.
- `en_fs.c` allocates and frees the steering container and calls init/cleanup as part of the netdev flow-steering lifecycle.
- Per-rule direct forwarding depends on channel count and direct TIRs in `mlx5e_rx_res`; FLOW_RSS depends on user-created RSS contexts from the RXFH context callbacks in `en_ethtool.c`.
- Rule validation reads `priv->channels.params.num_channels`, so channel changes in `en_ethtool.c` must continue to reject configurations that would invalidate existing ring-cookie assumptions.
- The installed flow tables live in `MLX5_FLOW_NAMESPACE_ETHTOOL`, separate from the base VLAN/L2/TTC namespace tables, but they ultimately direct traffic to mlx5 TIRs shared with the rest of RX handling.

## Risks

- `get_flow_table()` increments `num_rules` before all failure points. If namespace lookup or table creation fails, callers receive an error without an obvious decrement path, which is a fragile area to inspect when changing allocation behavior.
- Rule replacement deletes any existing rule at the requested location before allocating/installing the new rule. A failure during replacement can leave the old rule removed.
- Validation supports only a subset of ethtool masks. Unsupported TOS, traffic class, arbitrary VLAN masks, out-of-range locations, and invalid ring cookies must continue to fail clearly.
- FLOW_RSS rules retain RSS objects. Missing refcount decrement on error or cleanup would leak RSS contexts; premature decrement could leave hardware rules pointing at destroyed RSS resources.
- Tuple-count-based priority is central to rule ordering. Incorrect tuple counting or new flow types without matching priority ranges can cause broader rules to shadow more specific rules.
- `mlx5e_ethtool_get_all_flows()` linearly probes locations up to `MAX_NUM_OF_ETHTOOL_RULES`; changes to maximum rule count or sparse-rule behavior can affect query cost and user-visible ordering.
- Concurrent mutation safety relies on callers using the same locking discipline as the surrounding ethtool paths; direct use without `priv->state_lock` could race with channel/RSS teardown.

## Test/Build Signals

- Build coverage should include `CONFIG_MLX5_EN_RXNFC` enabled, because this file is only useful when RXNFC ethtool steering is compiled into the driver path.
- RXNFC tests should insert, replace, delete, count, get-one, and list-all rules for Ethernet, TCP/UDP IPv4, IP user, TCP/UDP IPv6, IPv6 user, VLAN-extended, MAC-extended, drop, direct-ring, and FLOW_RSS cases.
- Negative tests should cover invalid locations at or above `MAX_NUM_OF_ETHTOOL_RULES`, ring cookies outside `num_channels`, unsupported flow types, unsupported masks, invalid VLAN masks/VIDs, missing RSS contexts, and unsupported RXFH field selectors.
- Runtime validation should confirm that more specific rules win over less specific rules, table creation/destruction tracks rule refcounts, replacement failure semantics are understood, RSS context deletion is blocked or safe while rules reference it, and cleanup leaves no installed ethtool namespace flow tables.
- Useful diagnostic signals are netdev warnings for invalid flows, netdev errors on failed rule insertion, RSS refcount imbalance, and traffic steering mismatches between requested ring/RSS context and observed receive queue.
