# Research: sources/linux/drivers/clk/sunxi/clk-a20-gmac.c

## Purpose
This file implements the legacy A20/A31 GMAC clock as a small mux-plus-gate composite whose semantics are tightly coupled to Ethernet MAC operating mode.

## Important APIs/Data Structures
- `sun7i_a20_gmac_mux_table[]` maps logical parent indices to hardware selector values.
- `sun7i_a20_gmac_clk_setup()` allocates mux and gate components, requires exactly two parents, maps the register, and registers the composite clock.
- The large comment documents the intended MII/GMII/RGMII usage model and why only two parent choices are exposed.

## Control Flow
- Early OF init calls the setup function for matching nodes.
- The function validates `clock-output-names`, allocates components, validates that exactly two parents are present, maps the register, initializes the mux table and gate bit, registers the composite clock, and publishes it.

## Dependencies
- Linux clock-provider, MMIO, OF, OF-address, and slab helpers.

## Integration Points
- Matches `allwinner,sun7i-a20-gmac-clk`.
- Intended to be controlled only by the GMAC driver, which chooses parent and gate state to reflect PHY/MAC mode.

## Risks
- The comments explicitly warn that changing this clock independently of GMAC operation can break packet transmission.
- The implementation intentionally omits the optional external 125 MHz divider path for simplicity.

## Test/Build Signals
- Build signal is successful compilation and composite registration support.
- Runtime signals are correct parent selection for MAC mode and successful link traffic when driven by the GMAC driver.
