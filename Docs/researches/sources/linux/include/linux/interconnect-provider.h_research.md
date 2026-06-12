# Research: sources/linux/include/linux/interconnect-provider.h

## Purpose
Defines the provider-side API and topology data structures for the Linux interconnect framework.

## Important APIs/Data Structures
`struct icc_provider`, `struct icc_node`, `struct icc_node_data`, and `struct icc_onecell_data` model providers, graph nodes, phandle data, and onecell tables. APIs create/destroy nodes, link nodes, add/remove providers and nodes, aggregate bandwidth, translate firmware specs, and sync state, with disabled stubs under `!CONFIG_INTERCONNECT`.

Structures: `struct icc_node`, `struct of_phandle_args`, `struct icc_node_data`, `struct icc_onecell_data`, `struct icc_provider`.
Representative macros/constants: `icc_units_to_bps`.
Representative prototypes/inlines: `int (*set)(struct icc_node *src, struct icc_node *dst);`; `void (*pre_aggregate)(struct icc_node *node);`; `int (*get_bw)(struct icc_node *node, u32 *avg, u32 *peak);`; `void icc_node_destroy(int id);`; `int icc_node_set_name(struct icc_node *node, const struct icc_provider *provider, const char *name);`; `int icc_link_nodes(struct icc_node *src_node, struct icc_node **dst_node);`; `int icc_link_create(struct icc_node *node, const int dst_id);`; `void icc_node_add(struct icc_node *node, struct icc_provider *provider);`; `void icc_node_del(struct icc_node *node);`; `int icc_nodes_remove(struct icc_provider *provider);`.

## Control Flow
Provider drivers create nodes, link topology, register a provider with set/aggregate callbacks, and receive aggregated bandwidth requests from consumers to program hardware paths.

## Dependencies
- Direct includes: `linux/interconnect.h`.
- Configuration gates observed: `CONFIG_INTERCONNECT`.

## Integration Points
Works with `interconnect.h` consumer paths, device tree phandles, device model sync-state, and provider-specific hardware drivers.

## Risks
Topology graph and aggregation callbacks must be correct for all paths. Disabled-config stubs return errors or no-op, so providers must be guarded by config.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For interconnect headers, useful runtime signals are provider registration, path lookup, and bandwidth vote propagation under both enabled and disabled `CONFIG_INTERCONNECT` builds.
