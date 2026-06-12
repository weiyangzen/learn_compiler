# Research: sources/linux/drivers/dma/lpc18xx-dmamux.c

## Purpose
`lpc18xx-dmamux.c` implements a DMA router for the LPC18xx/43xx DMA MUX. It does not move data itself; instead it reserves mux slots, programs the CREG DMAMUX register through syscon/regmap, and rewrites OF DMA arguments so downstream DMA masters receive the routed request.

## Important APIs/Data Structures
- `struct lpc18xx_dmamux` stores a mux value and busy flag for one master request line.
- `struct lpc18xx_dmamux_data` owns the `dma_router`, regmap, mux array, request counts, and lock.
- Reservation/release callbacks: `lpc18xx_dmamux_reserve()` and `lpc18xx_dmamux_free()`.
- Probe/init path: `lpc18xx_dmamux_probe()` and `lpc18xx_dmamux_init()`.

## Control Flow
- Probe looks up the CREG syscon regmap, reads the local `dma-requests` property, reads the master controller's `dma-requests` via the `dma-masters` phandle, allocates one mux-tracking slot per master request, and registers an OF DMA router.
- On reservation, the router validates the three incoming args `(mux, value, request)`, resolves the downstream DMA master phandle, checks whether the mux slot is already busy, programs the mux bits through `regmap_update_bits()`, then rewrites the OF args to the downstream two-argument form.
- On release, the router just marks the mux slot free under lock; it does not proactively reset the hardware register.

## Dependencies
- Uses OF DMA router infrastructure, syscon/regmap, platform device helpers, and spinlocks.
- Depends on a `dma-masters` phandle pointing at the real DMA controller.

## Integration Points
- Sits in front of another DMA controller and transforms client DT requests into the downstream controller's argument format.
- Exposes a `dma_router` rather than a DMAengine device.

## Risks
- Hardware state is only updated on reserve, not explicitly reset on free; stale mux programming can persist until another client reuses the slot.
- The reservation path depends on exact DT argument ordering and property presence.
- Busy tracking is software-only, so external firmware or other drivers touching the same syscon bits could desynchronize the state model.

## Test/Build Signals
- No runtime self-tests exist; validation comes from successful router registration and correct client routing to the downstream DMA master.
- Build success depends on OF DMA router and syscon/regmap support.
- Error logs for invalid arg counts, invalid mux/value, or missing `dma-masters` are the main diagnostic signals.
