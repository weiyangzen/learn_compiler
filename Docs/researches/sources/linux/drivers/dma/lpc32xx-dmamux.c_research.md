# Research: sources/linux/drivers/dma/lpc32xx-dmamux.c

## Purpose
`lpc32xx-dmamux.c` implements a DMA router for LPC32xx request-signal multiplexing. It maps a small fixed set of named request signals onto alternate hardware sources by programming parent syscon bits and handing the rewritten request to the real DMA master.

## Important APIs/Data Structures
- `struct lpc32xx_dmamux` describes one multiplexable signal: signal ID, register/bit location, selectable source names, current mux value, and busy flag.
- `struct lpc32xx_dmamux_data` owns the router, regmap, and lock.
- Static `lpc32xx_muxes[]` is the routing table for supported signals.
- Reservation/release callbacks: `lpc32xx_dmamux_reserve()` and `lpc32xx_dmamux_release()`.
- Probe/init path: `lpc32xx_dmamux_probe()` and `lpc32xx_dmamux_init()`.

## Control Flow
- Probe resolves the parent syscon regmap from the DT parent node, initializes the router object, and registers it with OF DMA router infrastructure.
- Reservation expects three OF args, searches the static signal table, validates the mux-selection value, resolves the downstream `dma-masters` phandle, checks the software busy flag, programs the selected bit via `regmap_update_bits()`, then rewrites the argument list to the downstream two-argument form.
- Release only clears the software busy flag under lock.

## Dependencies
- Uses OF DMA routing, syscon/regmap, platform device helpers, and spinlocks.
- Depends on the parent node being a suitable syscon and on the client DT using the expected three-argument format.

## Integration Points
- Routes DMA requests to another DMA controller rather than acting as a DMAengine provider itself.
- The static signal table embeds platform knowledge about which peripherals share each request signal.

## Risks
- Like the LPC18xx router, free does not restore hardware mux bits, so last-programmed routing persists.
- The debug messages use `mux->name_sel1` in both branches, which weakens observability because the selected source name is not reported correctly.
- Only a fixed set of signal IDs is supported; unsupported but valid hardware configurations would require code changes rather than DT-only updates.

## Test/Build Signals
- No direct tests are present; operational validation is successful OF DMA router registration and correct downstream request routing.
- Build success depends on OF DMA router and regmap/syscon availability.
- Runtime diagnostics cover invalid arg counts, unsupported signal IDs, invalid selection values, and busy routes.
