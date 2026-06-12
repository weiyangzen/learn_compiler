# Research: sources/linux/drivers/dma/cv1800b-dmamux.c

## Purpose
This file implements a DMA request router/DMAMUX for Sophgo CV1800/SG2000 SoCs. It maps peripheral request IDs and CPU targets onto a small pool of DMA channels and exposes that routing through the OF DMA router interface.

## Important APIs/data structures
- `struct cv1800_dmamux_data`: router state containing `dma_router`, regmap access, spinlock, free/reserved map lists, and a bitmap of already-mapped peripheral IDs.
- `struct cv1800_dmamux_map`: records the assigned DMA channel, peripheral request ID, and CPU target for one route.
- `cv1800_dmamux_route_allocate()`: OF DMA router allocation callback that claims or reuses a mapping.
- `cv1800_dmamux_free()`: router free callback that clears the remap and interrupt-mux programming.

## Control flow
- `cv1800_dmamux_probe()` obtains the parent syscon regmap, allocates router state, initializes free/reserved lists, preallocates up to eight channel map objects, stores the regmap and free callback into `dma_router`, and registers the node with `of_dma_router_register()`.
- `cv1800_dmamux_route_allocate()` validates that the OF spec has two cells, interprets them as peripheral device ID and CPU ID, rewrites `dma_spec->args_count` to one cell for the downstream DMA master, resolves the first `dma-masters` phandle, and then under the spinlock either reuses an existing reserved map for the same `(peripheral,cpu)` pair or removes one from the free list.
- It programs the channel-remap register and interrupt mux bits through `regmap_set_bits()` / `regmap_update_bits()`, rewrites `dma_spec->args[0]` to the chosen channel ID, and returns the `struct cv1800_dmamux_map` as `route_data`.
- `cv1800_dmamux_free()` uses `route_data` to clear the remap entry and reset interrupt mux selection when the channel is released.
- `cv1800_dmamux_remove()` unregisters the OF DMA controller/router state.

## Dependencies
- OF DMA router framework and `struct dma_router`.
- Parent syscon regmap access via `device_node_to_regmap()`.
- Lockless linked-list primitives (`llist`) plus a spinlock for route allocation/free serialization.

## Integration points
- Platform driver `cv1800-dmamux` matches `sophgo,cv1800b-dmamux`.
- Sits between DMA clients and the real DMA master described by the `dma-masters` phandle.
- Returns route metadata to DMAEngine core so `dma_chan_put()` can call `route_free()` later.

## Risks
- `cv1800_dmamux_free()` clears hardware programming but does not move the map back from `reserve_maps` to `free_maps` or clear the peripheral bitmap, so channels appear never reusable once reserved.
- The code assumes only one `dma-masters` entry and always uses index 0.
- Device/CPU validation is range-based only; it does not validate against SoC-specific routing restrictions beyond the register bitfield size.

## Test/build signals
- Build/runtime dependency on `of_dma_router_register()` marks this as a router rather than a DMA controller.
- Probe intentionally tolerates failure to allocate some channel map objects but fails if none are available, which is a concrete bring-up behavior.
- Debug logs announce channel registration and free events with request and CPU IDs.
