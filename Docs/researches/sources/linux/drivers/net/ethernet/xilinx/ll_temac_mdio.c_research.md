# Research: sources/linux/drivers/net/ethernet/xilinx/ll_temac_mdio.c

## Purpose
This file implements the MDIO bus adapter for Xilinx LL TEMAC. It routes PHY register reads and writes through the TEMAC indirect register mechanism.

## Important APIs/Data Structures
- MDIO callbacks: `temac_mdio_read()` and `temac_mdio_write()`.
- Public lifecycle: `temac_mdio_setup(struct temac_local *lp, struct platform_device *pdev)` and `temac_mdio_teardown(struct temac_local *lp)`.
- Uses `struct temac_local` fields `indirect_lock`, `mii_bus`, and `dev`.

## Control Flow
Setup reads an optional MDIO clock frequency from device tree or platform data, derives a clock divisor, enables the MDIO controller through `XTE_MC_OFFSET`, allocates an `mii_bus`, assigns ID/name/read/write/parent/private fields, stores it in `lp->mii_bus`, and registers it with `of_mdiobus_register()`. MDIO reads write PHY/reg selection into `XTE_LSW0_OFFSET` and initiate an indirect read from `XTE_MIIMAI_OFFSET`; writes load `XTE_MGTDR_OFFSET` then initiate a write through `XTE_MIIMAI_OFFSET`. Teardown unregisters the bus.

## Dependencies
- Linux MII/PHY, OF, OF address, OF MDIO, platform data, platform device, IO, mutex, and slab APIs.
- Indirect register helpers and register offsets from `ll_temac.h`.

## Integration Points
- Called from `temac_probe()` and `temac_remove()` in `ll_temac_main.c`.
- Supplies the PHY bus used by PHYLIB connection paths.
- Shares `lp->indirect_lock` with general TEMAC indirect register access to avoid overlapping MDIO and MAC transactions.

## Risks
- Clock divisor calculation clamps but depends on an accurate `clock-frequency` or platform value; wrong values can break MDIO timing.
- `temac_mdio_teardown()` assumes `lp->mii_bus` is valid.
- MDIO registration uses the TEMAC device node for OF scanning, so device-tree layout must match PHY child expectations.

## Test/Build Signals
- Build is part of `ll_temac.o`.
- Runtime signals include successful `of_mdiobus_register()`, readable PHY IDs, correct PHY attachment, and debug messages showing MDIO read/write activity.
