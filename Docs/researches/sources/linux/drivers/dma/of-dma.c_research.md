# Research: sources/linux/drivers/dma/of-dma.c

## Purpose
This file provides generic device-tree DMA helper infrastructure. It keeps a global registry of DMA controllers and routers, translates DT `dmas` references into `dma_chan` objects, and exposes common translation helpers for simple filter-based and channel-ID-based DMA providers.

## Important APIs and Data Structures
- Global registry: `of_dma_list` protected by `of_dma_lock`.
- `struct of_dma` instances: not defined here, but this file populates their node pointer, translation callback, optional route-allocation callback, router metadata, and controller-specific data.
- `of_dma_controller_register()` / `of_dma_controller_free()`: add and remove regular DMA providers from the registry.
- `of_dma_router_register()`: registers a DMA router as a special controller whose translation path first rewrites the DMA specifier.
- `of_dma_request_slave_channel()`: public API that resolves a named DMA reference from a client node.
- `of_dma_simple_xlate()`: helper for one-cell filter-param providers using `__dma_request_channel()`.
- `of_dma_xlate_by_chan_id()`: helper for one-cell providers that want to match directly on `chan_id`.
- `of_dma_router_xlate()`: chained translation path for router devices, including route setup and route teardown on failure.

## Control Flow
- DMA providers call `of_dma_controller_register()` or `of_dma_router_register()`, which allocate an `of_dma` object, fill callback/data fields, and append it to the global list under mutex protection.
- A client requesting a named DMA channel calls `of_dma_request_slave_channel()`. The helper checks that `dmas` exists, validates `dma-names`, and then iterates candidate indices using an atomic rotating start offset to approximate load distribution across duplicate names.
- For each matching name, `of_dma_match_channel()` parses the corresponding phandle entry into an `of_phandle_args`.
- Under the global mutex, `of_dma_find_controller()` looks up the registered controller whose DT node matches the phandle target.
- If found, the controller’s `of_dma_xlate()` callback is invoked to return a `dma_chan`; if missing, the helper returns `-EPROBE_DEFER` semantics.
- Router registrations substitute `of_dma_router_xlate()` as the translation callback. That path asks the router driver to allocate route data and rewrite the phandle target, translates the rewritten target via the real controller, optionally calls `device_router_config`, and frees route state on failure.
- Helpers `of_dma_simple_xlate()` and `of_dma_xlate_by_chan_id()` are thin wrappers around generic dmaengine channel lookup logic.

## Dependencies
- OF core APIs for phandle parsing and string/property lookup.
- DMAEngine channel request/release APIs, including `__dma_request_channel()`, `dma_get_slave_channel()`, and `dma_release_channel()`.
- Global kernel list, mutex, slab allocation, and atomic APIs.

## Integration Points
- Central glue for DMA providers that register DT translation callbacks.
- Central consumer entry point for named DT DMA lookups via `of_dma_request_slave_channel()`.
- Router support integrates with `struct dma_router` and optional `device_router_config` callbacks on the target `dma_device`.
- Exports the registration and translation helpers as GPL symbols for reuse by many drivers.

## Risks
- The controller registry is global; stale registration or missed `of_dma_controller_free()` would affect unrelated clients.
- Router translation depends on the router driver balancing node references and freeing route data correctly; this file explicitly compensates with `of_node_put()` after translated lookups.
- `of_dma_request_slave_channel()` silently returns `-ENODEV` when `dmas` is absent, so misdescribed DT clients can fail without a strong signal.
- Load distribution across duplicate channel names is only approximate and based on a global atomic index, not on actual channel availability or fairness.

## Test/Build Signals
- Exported symbols are `of_dma_controller_register`, `of_dma_controller_free`, `of_dma_router_register`, `of_dma_request_slave_channel`, `of_dma_simple_xlate`, and `of_dma_xlate_by_chan_id`.
- Error and debug messages are emitted for missing registration data, missing `dma-names`, and unfound controllers.
- There is no driver probe/remove path here; the file’s main build signal is successful linkage into DMA providers and consumers.
