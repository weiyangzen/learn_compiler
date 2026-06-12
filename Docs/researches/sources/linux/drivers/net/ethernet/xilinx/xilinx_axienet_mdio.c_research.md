# Research: sources/linux/drivers/net/ethernet/xilinx/xilinx_axienet_mdio.c

## Purpose
This file implements the MDIO bus support used by the Xilinx AXI Ethernet driver. It programs the AXI Ethernet MDIO management registers, calculates the MDC clock divisor, registers an OF-backed `mii_bus`, and tears that bus down when the parent Ethernet device is removed.

## Important APIs and Data Structures
- `axienet_mdio_setup(struct axienet_local *lp)` allocates and registers the MDIO bus and stores it in `lp->mii_bus`.
- `axienet_mdio_teardown(struct axienet_local *lp)` unregisters and frees the bus.
- `axienet_mdio_read()` and `axienet_mdio_write()` are the `mii_bus` register access callbacks.
- `axienet_mdio_enable()` computes `lp->mii_clk_div` from the AXI clock or legacy CPU `clock-frequency` fallback and optional child `mdio` node `clock-frequency`.
- Register access uses `axienet_ior()`, `axienet_iow()`, and `axinet_ior_read_mcr()` from the shared AXI Ethernet header.

## Control Flow
Setup allocates a `mii_bus`, fills its ID, name, callbacks, parent, and private pointer, finds an optional `mdio` child node, enables the MDIO hardware clock, waits for the controller to become ready, and calls `of_mdiobus_register()`. Each read or write enables MDC, waits for readiness, programs the MDIO command/data registers, waits for completion, disables MDC, and returns either the 16-bit read value or an error. Teardown unregisters and frees the bus and clears `lp->mii_bus`.

## Dependencies
This file depends on the AXI Ethernet private data and register definitions in `xilinx_axienet.h`, Linux `mii_bus`/OF MDIO registration, OF address helpers, clock APIs, jiffies/polling helpers, and the parent driver's clock and MMIO setup. It assumes the parent has already enabled the AXI clock and mapped MAC registers before MDIO setup is attempted.

## Integration Points
The main AXI Ethernet driver calls `axienet_mdio_setup()` during probe before phylink creation and calls teardown during cleanup/remove. The registered bus is consumed by OF PHY lookup, phylink, and optional PCS discovery. MDIO reset sensitivity is handled in the main driver by locking MDIO around MAC/DMA resets.

## Risks
Clock divisor calculation can overflow or divide incorrectly if device-tree clock data is absent or unrealistic; the code falls back to a default host clock and reports non-standard MDIO frequencies. A failed `of_mdiobus_register()` must leave MDC disabled and free the bus. Because reset of AXI Ethernet can reset MDIO, callers must avoid concurrent MDIO transactions during reset. Read/write callbacks return polling errors directly, so timeout behavior is visible to PHY probing and phylink.

## Test and Build Signals
Build requires the AXI Ethernet header and `CONFIG_OF_MDIO`/PHY infrastructure reachable through the parent driver. Runtime signals include MDIO divisor logs, `of_mdiobus_register()` success or failure, and PHY discovery under the MDIO child node. Tests should exercise PHY register reads/writes through phylink/ethtool, probe with default and explicit `clock-frequency`, probe without an `mdio` child, and reset/open cycles that could race MDIO access.
