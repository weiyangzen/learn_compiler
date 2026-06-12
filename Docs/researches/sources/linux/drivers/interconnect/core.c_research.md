# Research: sources/linux/drivers/interconnect/core.c

## Purpose
`core.c` is the central Linux interconnect framework implementation. It registers providers and nodes, discovers paths between source and destination nodes, attaches per-consumer requests to each hop, aggregates bandwidth constraints, applies provider callbacks, exposes debugfs summaries, and handles boot-time sync of initial bandwidth floors.

## Important APIs/Data Structures
Global state includes `icc_idr` for node IDs, `icc_providers`, `providers_count`, `synced_state`, `icc_lock`, and `icc_bw_lock`. Important exported APIs include path acquisition (`of_icc_get_by_index()`, `of_icc_get()`, `icc_get()`, `devm_of_icc_get()`), request mutation (`icc_set_bw()`, `icc_set_tag()`, `icc_enable()`, `icc_disable()`, `icc_put()`), topology creation (`icc_node_create()`, `icc_node_create_dyn()`, `icc_node_destroy()`, `icc_node_add()`, `icc_link_create()`, `icc_link_nodes()`), provider lifecycle (`icc_provider_init()`, `icc_provider_register()`, `icc_provider_deregister()`), translation (`of_icc_xlate_onecell()`, `of_icc_get_from_provider()`), and synchronization (`icc_sync_state()`). Private `struct icc_path` and `struct icc_req` are declared in `internal.h`.

## Control Flow
Path lookup parses device tree phandle pairs or node names, resolves providers through `xlate` or `xlate_extended`, then uses breadth-first traversal in `path_find()` to construct a request array through `path_init()`. `icc_set_bw()` updates every hop request, calls `aggregate_requests()` for each node, invokes provider `set()` callbacks through `apply_constraints()`, and rolls back to the old request if hardware programming fails. Node registration initializes current hardware bandwidth through `get_bw()` and applies initial constraints until `icc_sync_state()` clears the boot floor.

## Dependencies
The file depends on OF parsing, debugfs, IDR, list/hlist infrastructure, mutexes, tracepoints from `trace.h`, and provider callbacks defined by `<linux/interconnect-provider.h>`.

## Integration Points
Every provider driver in this subset uses the exported node/provider APIs. Consumer drivers enter through `of_icc_get*()`, `icc_set_bw()`, and optional bulk wrappers. Debugfs clients use `icc_debugfs_client_init()` and the private `icc_get()` declaration from `internal.h`.

## Risks
Lock ordering is delicate: topology uses `icc_lock`, while bandwidth updates use `icc_bw_lock`, and removal paths take both. `path_find()` mutates temporary traversal fields in nodes, so missed cleanup would poison later searches. Rollback after provider `set()` failure best-effort reapplies constraints but cannot guarantee hardware restored successfully. `icc_provider_deregister()` only warns on active users.

## Test/Build Signals
`device_initcall(icc_init)` installs debugfs entries and counts providers from device tree. `icc-kunit.c` covers topology, aggregation, tags, bulk operations, and enable/disable behavior. Provider compile coverage comes through many vendor Kconfig options that call these exports.
