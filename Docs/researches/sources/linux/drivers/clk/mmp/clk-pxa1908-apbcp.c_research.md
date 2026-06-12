# Research: sources/linux/drivers/clk/mmp/clk-pxa1908-apbcp.c

## Purpose
- Implements the smaller PXA1908 APBCP peripheral clock driver for the secondary APB companion block.

## Important APIs/Data Structures
- `struct pxa1908_clk_unit` holds the onecell provider and mapped APBCP base.
- `apbcp_gate_clks[]` models UART2, TWSI2, and AICER/RIPC gates.
- `apbcp_mux_clks[]` adds the UART2 parent selector between `pll1_117` and `uart_pll`.

## Control Flow
- Probe allocates state, maps the register block, initializes the provider sized for four clocks, then registers the mux and gate descriptors.
- UART2 is modeled as mux followed by gate. TWSI2 and AICER are direct gates.

## Dependencies
- Uses `dt-bindings/clock/marvell,pxa1908.h` and the common MMP clock helper library.

## Integration Points
- Exposed as a `module_platform_driver()` for `marvell,pxa1908-apbcp`.
- Supplies APBCP clock IDs to other PXA1908 drivers through the standard onecell provider.

## Risks
- As in related MMP descriptor files, the correctness of mask/value encodings is entirely data-driven.
- The driver does not publish resets for this block; any reset handling must live elsewhere.

## Test/Build Signals
- Build signal: OF-bound platform driver.
- Runtime signal: probe propagates allocation and `ioremap` failures; helper functions handle registration diagnostics.
