# Research: sources/linux/drivers/dma/stm32/stm32-dmamux.c

## Purpose
This file implements the STM32 DMAMUX router driver. It allocates DMAMUX output slots, maps incoming peripheral request IDs to downstream DMA masters, rewrites OF DMA arguments for the selected master, and preserves routing state across runtime and system power transitions.

## Important APIs/Data Structures
- `struct stm32_dmamux` records one active route: selected DMA master index, original request ID, and allocated channel ID.
- `struct stm32_dmamux_data` owns the router state: `struct dma_router`, clock, MMIO base, request counts, a lock, a bitmap of in-use outputs, suspend backup registers, and per-master request-capacity metadata.
- `stm32_dmamux_route_allocate()` is the central allocation routine used by `of_dma_router_register()`.
- `stm32_dmamux_free()` tears down one route, clears the DMAMUX channel register, frees the bitmap slot, and drops the runtime PM reference.
- Probe/PM entry points are `stm32_dmamux_probe()`, `stm32_dmamux_runtime_suspend()`, `stm32_dmamux_runtime_resume()`, `stm32_dmamux_suspend()`, and `stm32_dmamux_resume()`.

## Control Flow
1. `stm32_dmamux_probe()` reads the `dma-masters` phandle list and optional `dma-requests`, validates that all masters match the supported classic STM32 DMA controller, allocates driver state, maps registers, enables the clock, optionally resets the block, clears all channel configuration registers, and registers a DMA router with `of_dma_router_register()`.
2. On a client request, `stm32_dmamux_route_allocate()` validates the three-cell DMAMUX spec, allocates a free output slot from the bitmap, determines which DMA master owns that slot, rewrites the OF DMA arguments into the downstream master’s four-cell format, writes the chosen request ID into the correct `CCR`, and returns a small route token.
3. When the consumer releases the route, `stm32_dmamux_free()` clears the `CCR`, frees the bitmap entry, and drops runtime PM.
4. System suspend/resume snapshots and restores each `CCR` register so routing survives low-power transitions.

## Dependencies
- Depends on OF DMA router infrastructure (`struct dma_router`, `of_dma_router_register()`), classic STM32 DMA masters, runtime PM, reset control, and a clock.
- The hardcoded compatible match for downstream masters is `"st,stm32-dma"`, so the router is coupled to that controller family.

## Integration Points
- Sits between OF DMA clients and downstream DMA controllers by mutating `struct of_phandle_args`.
- Uses `dma-masters` phandles to locate and target each underlying DMA engine.
- Relies on the downstream controller accepting a four-argument DMA spec where the DMAMUX channel ID is packed into bits 31:16 of `args[3]`.

## Risks
- Channel allocation is first-fit against a 32-bit bitmap; exhaustion returns `-ENOMEM` even though the underlying issue is logical resource depletion.
- The route allocator rewrites OF DMA arguments in place, so callers depend on the downstream controller interpreting the transformed cell layout exactly.
- Runtime PM calls are performed inside a spinlocked region in the allocate/free paths, which is a delicate pattern and assumes those calls are safe in this usage context.
- The router supports only classic STM32 DMA masters here; integrating other downstream controllers would require code changes.

## Test/Build Signals
- Probe diagnostics report missing masters, excessive request counts, missing clocks, and defaulted `dma-requests`.
- Runtime signals include successful route mapping/unmapping debug messages and correct resume-time restoration of `CCR` values.
- Buildability depends on OF DMA router support and the presence of the classic STM32 DMA driver symbol chain.
