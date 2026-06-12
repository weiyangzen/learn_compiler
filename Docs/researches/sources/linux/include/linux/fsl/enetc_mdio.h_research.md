# Research: sources/linux/include/linux/fsl/enetc_mdio.h

## Purpose
`enetc_mdio.h` declares MDIO and PCS support helpers for NXP/Freescale ENETC hardware.

## Important APIs/Data Structures
PCS register offsets and bitfields describe link timers and SGMII interface mode. `enum enetc_pcs_speed` maps 10/100/1000/2500 modes, with 2500 sharing the gigabit encoding. `struct enetc_mdio_priv` stores an ENETC hardware pointer and MDIO base. APIs provide Clause 22 and Clause 45 MDIO read/write operations and `enetc_hw_alloc()`, with `-EINVAL` stubs when `CONFIG_FSL_ENETC_MDIO` is unreachable.

## Control Flow
Network drivers allocate ENETC hardware access, configure PCS registers, and service MDIO bus read/write callbacks for PHY access.

## Dependencies
It includes `linux/phy.h` and references `struct enetc_hw`, `struct mii_bus`, `struct device`, and MMIO registers.

## Integration Points
ENETC Ethernet drivers, PHYLIB/MDIO bus infrastructure, and PCS link-mode setup integrate through this header.

## Risks
Configuration must account for the documented 2.5G SGMII encoding quirk. Stubbed builds return `-EINVAL`, so callers must handle unavailable MDIO support.

## Test/Build Signals
Build with reachable and unreachable ENETC MDIO configs, MDIO C22/C45 transactions, PHY probe, and PCS SGMII mode setup validate behavior.
