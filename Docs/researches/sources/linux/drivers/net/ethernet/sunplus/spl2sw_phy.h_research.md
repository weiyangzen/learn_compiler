# Research: sources/linux/drivers/net/ethernet/sunplus/spl2sw_phy.h

## Purpose
This header declares PHY connection and teardown helpers for the Sunplus Ethernet driver.

## Important APIs/Data Structures
It exposes `spl2sw_phy_connect(struct spl2sw_common *comm)` and `spl2sw_phy_remove(struct spl2sw_common *comm)`.

## Control Flow
There is no executable control flow. The declarations define the PHY lifecycle calls used by probe and remove.

## Dependencies
It depends on the shared Sunplus common structure being declared by prior includes. The implementation uses PHYLIB and OF PHY nodes stored in per-port private state.

## Integration Points
`spl2sw_driver.c` calls connect after netdev setup and remove during platform removal. The open/stop callbacks depend on successful connection because they call `phy_start()` and `phy_stop()` through `ndev->phydev`.

## Risks
No preconditions are encoded in the header. Calling open paths without prior successful connection would dereference missing PHY state.

## Test/Build Signals
Build catches prototype drift. Runtime validation is PHY connection and clean disconnect during probe/remove and interface cycling.
