# Research: sources/linux/drivers/dma/ti/dma-crossbar.c

## Purpose
This file implements DMA router support for TI SoC DMA crossbars. It allocates and programs crossbar routes so device-tree DMA requests can be translated into the underlying EDMA or SDMA master request lines on AM335x/AM437x and DRA7-class platforms.

## Important APIs/Data Structures
- `struct ti_am335x_xbar_data`: AM335x crossbar state with MMIO base, DMA router handle, and request count limits.
- `struct ti_am335x_xbar_map`: records one AM335x route’s DMA line and mux value for later unmap.
- `struct ti_dra7_xbar_data`: DRA7 crossbar state with MMIO base, DMA router, mutex, in-use bitmap, safe reset value, and request-line geometry.
- `struct ti_dra7_xbar_map`: records one DRA7 route’s input and allocated output line.
- Router callbacks: `ti_am335x_xbar_route_allocate`, `ti_am335x_xbar_free`, `ti_dra7_xbar_route_allocate`, `ti_dra7_xbar_free`.
- Probe dispatch: `ti_dma_xbar_probe`, with family-specific helpers `ti_am335x_xbar_probe` and `ti_dra7_xbar_probe`.

## Control Flow
- The top-level probe matches the compatible string and dispatches to the AM335x or DRA7 setup path.
- AM335x probe validates the DMA master type, reads request counts from DT or defaults them, maps the register block, clears all lines, and registers an OF DMA router.
- AM335x route allocation validates three DMA arguments, looks up the DMA master phandle, allocates a route record, rewrites the OF args to the master’s expected two-argument form, programs the mux byte for the chosen DMA line, and returns route state for later cleanup.
- DRA7 probe validates the master, allocates a bitmap for output request usage, reads optional safe-map and reserved-request ranges, clears all non-reserved outputs to the safe value, and registers an OF DMA router.
- DRA7 route allocation finds the first free output bit under a mutex, rewrites the caller’s DMA request argument to the allocated master-side line plus any SDMA offset, programs the selected crossbar input into that output slot, and returns route state.
- Route free callbacks restore the line to `0` or `safe_val` and release the software bookkeeping.

## Dependencies
- OF DMA router framework (`of_dma_router_register` and `struct dma_router`).
- Device tree properties including `dma-masters`, `dma-requests`, `ti,dma-safe-map`, and `ti,reserved-dma-request-ranges`.
- Platform MMIO mapping and simple byte/word register writes.

## Integration Points
- Sits between peripheral DT nodes and the underlying DMA master provider, rewriting OF DMA specifiers before normal DMA channel lookup continues.
- Supports both EDMA and SDMA masters on DRA7 via `ti_dra7_master_match` and the `dma_offset` distinction.
- Selected indirectly by TI EDMA or OMAP DMA Kconfig options on supported platforms.

## Risks
- Route allocation mutates `dma_spec` in place; incorrect argument rewriting would break downstream DMA provider lookup.
- AM335x treats event 60-63 specially because the register byte order differs; that branch is essential for correctness.
- DRA7 route exhaustion returns `-ENOMEM`, so systems with many dynamic clients can fail at runtime once the bitmap fills.
- Reserved request ranges must be parsed correctly or the driver may overwrite firmware- or bootloader-owned routes.

## Test/Build Signals
- Build-time signal: `arch_initcall(omap_dmaxbar_init)` registers the platform driver very early for OF routing.
- Runtime success indicators: router registration succeeding and debug logs showing route mapping/unmapping.
- Runtime failure indicators: unsupported master node errors, invalid request number logs, or exhausted free DMA request lines.

