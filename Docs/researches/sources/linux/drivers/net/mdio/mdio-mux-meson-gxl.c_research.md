# Research: sources/linux/drivers/net/mdio/mdio-mux-meson-gxl.c

## Purpose
Implements the Amlogic GXL MDIO mux/glue block switching between an external MDIO path and an internal PHY.

## Important APIs/Data Structures
`struct gxl_mdio_mux` stores the mapped glue registers and mux handle. The switch callback accepts child IDs `0` external and `1` internal and programs ETH_REG2/3/4.

## Control Flow
Probe allocates state, maps registers, enables the reference clock, and initializes child mux buses with `mdio_mux_init`. Switching internal configures the embedded PHY, writes a runtime PHY ID expected by the Meson GXL PHY driver, enables the PHY, and waits for power-up. Switching external resets the register path to external selection. Remove uninitializes mux children.

## Dependencies
Depends on MDIO mux core, platform MMIO, common clock consumer APIs, delay helpers, and PHYLIB.

## Integration Points
Matched by `amlogic,gxl-mdio-mux`. It links MDIO child selection to embedded PHY setup consumed by `drivers/net/phy/meson-gxl.c`.

## Risks
The internal PHY ID is arbitrary but must match the PHY driver. Fixed delays are used for power-up. Invalid child `reg` values return `-EINVAL` and prevent access.

## Test/Build Signals
Build under `CONFIG_MDIO_BUS_MUX_MESON_GXL`. Runtime signals include child bus registration, correct internal/external switching, internal PHY probe with expected ID, and cleanup on remove.
