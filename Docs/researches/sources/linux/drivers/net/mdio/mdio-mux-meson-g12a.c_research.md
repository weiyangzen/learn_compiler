# Research: sources/linux/drivers/net/mdio/mdio-mux-meson-g12a.c

## Purpose
Implements the Amlogic G12A MDIO mux/glue block that switches between external MDIO and the internal Ethernet PHY, including internal PHY PLL registration.

## Important APIs/Data Structures
`struct g12a_mdio_mux` stores registers, mux handle, and PLL clock. `struct g12a_ephy_pll` implements common clock framework operations for the embedded PHY PLL. The mux switch supports child IDs `0` external and `1` internal.

## Control Flow
Probe maps registers, enables peripheral clock, registers a read-only input mux and PLL clock, then initializes child MDIO buses with `mdio_mux_init`. Switching to internal enables the PLL, programs PHY ID/control registers, selects internal SMI source, and delays for power-up. Switching to external resets the mux and disables the PLL if enabled. Remove uninitializes mux buses and disables the PLL.

## Dependencies
Depends on MDIO mux core, common clock framework, platform MMIO, delay/iopoll helpers, and PHYLIB.

## Integration Points
Matched by `amlogic,g12a-mdio-mux`. It bridges MDIO bus selection with clock/PHY glue required by the Amlogic internal PHY.

## Risks
PLL magic register values and lock polling are hardware-specific. The driver uses `__clk_is_enabled`, so clock state assumptions matter. Internal PHY address and mode are fixed to expected platform values.

## Test/Build Signals
Build under `CONFIG_MDIO_BUS_MUX_MESON_G12A`. Runtime signals include PLL registration, successful external and internal child bus access, internal PHY power-up after selection, and PLL disable when returning external/removing.
