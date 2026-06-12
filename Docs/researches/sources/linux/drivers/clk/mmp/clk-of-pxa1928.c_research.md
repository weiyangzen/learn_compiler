# Research: sources/linux/drivers/clk/mmp/clk-of-pxa1928.c

## Purpose
- Initializes the split PXA1928 clock domains: MPMU roots, APMU peripheral clocks, and APBC peripheral clocks.

## Important APIs/Data Structures
- `struct pxa1928_clk_unit` tracks separate MMIO bases for MPMU, APMU, APBC, and APBCP plus shared onecell data.
- Static tables define fixed roots/factors, UART factor programming, APBC mux/gates, APMU SDH mux/div/gates, and reset mappings.
- There are three entry points: `pxa1928_mpmu_clk_init()`, `pxa1928_apmu_clk_init()`, and `pxa1928_apbc_clk_init()`.

## Control Flow
- The MPMU initializer only maps the MPMU block and registers root/factor clocks via `pxa1928_pll_init()`.
- The APMU initializer creates a provider sized for `APMU_NR_CLKS` and registers SDH/USB/HSIC clocks.
- The APBC initializer creates a provider sized for `APBC_NR_CLKS`, registers UART/SSP muxes and APB gates, then publishes resets.

## Dependencies
- Consumes `dt-bindings/clock/marvell,pxa1928.h`.
- Reuses the shared MMP clock and reset helpers.

## Integration Points
- Uses three `CLK_OF_DECLARE()` hooks for separate DT compatibles, matching the hardware split.
- Reset cells are derived from APBC gate descriptors and use the same clock IDs for reset phandle translation.

## Risks
- The unit object is allocated independently in each initializer, so the root/peripheral domains are only loosely coupled by clock names rather than shared state.
- `uart_pll` is registered but not stored in the onecell table, so consumers must resolve it by name/path rather than ID.

## Test/Build Signals
- Build signal: three early-init registration points rather than a module.
- Runtime signal: each init function logs MMIO mapping failures; helper registration code emits per-clock errors.
