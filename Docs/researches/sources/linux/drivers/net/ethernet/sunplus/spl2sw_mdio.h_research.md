# Research: sources/linux/drivers/net/ethernet/sunplus/spl2sw_mdio.h

## Purpose
This header declares the Sunplus MDIO bus lifecycle functions.

## Important APIs/Data Structures
The exported declarations are `spl2sw_mdio_init(struct spl2sw_common *comm)` and `spl2sw_mdio_remove(struct spl2sw_common *comm)`.

## Control Flow
No executable flow is present. The functions declared here are called from platform probe and remove/error paths.

## Dependencies
It requires `struct spl2sw_common` to be visible through prior includes. The implementation depends on Linux MDIO and OF helpers.

## Integration Points
`spl2sw_driver.c` calls these APIs around netdev/PHY setup. `spl2sw_phy.c` later relies on the MDIO bus registration so `of_phy_connect()` can bind PHY devices.

## Risks
The init function returns `u32` even though it propagates negative errno values. This works in many call contexts only because the caller stores the result in signed `int`, but the prototype is semantically misleading.

## Test/Build Signals
Build catches declaration drift. Runtime evidence is successful MDIO registration and PHY attachment.
