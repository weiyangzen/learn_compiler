# Research: sources/linux/drivers/comedi/drivers/ni_routes.c

## Purpose

`ni_routes.c` is a helper module that turns NI global signal names into device-specific routing information. It does not drive hardware directly. Instead, it binds together per-family route-value tables and per-board valid-route sets so other NI Comedi drivers can validate routes, enumerate available connections, and convert symbolic routes into register values.

## Important APIs and data structures

- `struct ni_route_tables` is the core output bundle: it holds a pointer to a device-family route-value matrix and a pointer to a board-specific `struct ni_device_routes`.
- `ni_assign_device_routes()` resolves those two tables from a device family name, board name, and optional alternate board name.
- `ni_count_valid_routes()` and `ni_get_valid_routes()` enumerate routes that are both board-valid and family-implementable.
- `ni_sort_device_routes()` computes `n_route_sets`, sorts route sets by destination, and sorts each route set’s source list for later binary search.
- `ni_find_route_set()`, `ni_route_set_has_source()`, `ni_lookup_route_register()`, `ni_route_to_register()`, and `ni_find_route_source()` are the main query helpers used by consumers that need validation, forward lookup, or reverse lookup.
- The `RVi(table, src, dest)` macro is the low-level indexing helper for the flattened route-value matrix.

## Control flow

Module initialization is simple: `ni_routes_module_init()` calls `ni_sort_all_device_routes()`, which walks `ni_device_routes_list[]` and sorts every board route table in place. That preprocessing enables fast binary searches later.

Consumers begin by calling `ni_assign_device_routes()`, which zeroes the output structure and then resolves a family route-value matrix plus a valid-route table, optionally retrying with an alternate board name. Enumeration APIs then walk every `ni_route_set` and source entry, counting or exporting only those routes that have a nonzero register encoding. The enumeration logic also accepts certain indirect RTSI routes if direct routing is absent but an intermediate RGOUT0 or RTSI board line exists.

Lookup flows bifurcate into two cases. `ni_lookup_route_register()` only consults the family route-value matrix and ignores whether a route is board-valid. `ni_route_to_register()` first validates the route against the sorted board route sets and then returns the register value, again with special handling for indirect RTSI paths. `ni_find_route_source()` performs the reverse mapping from register value plus destination back to a symbolic source name.

## Dependencies

- Linux support libraries for memory helpers, binary search, and sorting.
- Comedi base types from `linux/comedi.h`.
- Local routing metadata headers: `ni_routes.h`, `ni_routing/ni_route_values.h`, and `ni_routing/ni_device_routes.h`.
- The implementation assumes the external tables `ni_all_route_values[]` and `ni_device_routes_list[]` are already compiled in and structurally well-formed.

## Integration points

- NI hardware drivers such as the shared MIO core call `ni_assign_device_routes()` during attach and then store the resulting tables in per-device private state.
- Drivers can expose `ni_get_valid_routes()` results to user space through Comedi device-config callbacks once routing tables are assigned.
- Counter and terminal-routing logic can use `ni_route_to_register()` and `ni_find_route_source()` to bridge between symbolic NI names and board register programming.
- The alternate-board-name fallback in `ni_assign_device_routes()` is an explicit integration hook for boards that share a routing topology under multiple product names.

## Risks

- The module mutates the imported `ni_device_routes` tables in place during init by sorting them. That is efficient, but it means callers rely on the tables being writable and initialized exactly once.
- Correctness depends on two distinct datasets staying aligned: the family route-value matrix and the board-valid route list. Missing either side yields partial assignment or route rejection.
- Some routes are treated as indirectly valid through RTSI intermediates, which is convenient but adds subtle semantics to enumeration and register conversion.
- Reverse lookup in `ni_find_route_source()` does not validate the source against board-specific allowed routes; it only searches the family matrix for a matching encoded value.

## Test/build signals

- The module has its own `module_init`/`module_exit` pair and exports its helper APIs with `EXPORT_SYMBOL_GPL`, signaling that it is intended as shared infrastructure rather than a private static library.
- Build success depends on the generated/static routing datasets being present and type-compatible with the helper code.
- Initialization-time sorting is the main local sanity step; there are no runtime self-tests in this file, so incorrect route tables would likely surface only when a consumer performs lookups or enumeration.
- The comments clearly distinguish “board-valid” routes from “family-known register encodings,” which is an important conceptual signal for testing route-related behavior.
