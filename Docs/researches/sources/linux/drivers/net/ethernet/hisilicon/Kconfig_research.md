# Research: sources/linux/drivers/net/ethernet/hisilicon/Kconfig

## Purpose
Defines Kconfig options for Hisilicon Ethernet drivers, including legacy platform MACs, HNS/HNS3 framework pieces, and the PCI-based HIBMCGE BMC Gigabit Ethernet driver.

## Important APIs/Data Structures
Configuration symbols include `NET_VENDOR_HISILICON`, `HIX5HD2_GMAC`, `HISI_FEMAC`, `HIP04_ETH`, `HI13X1_GMAC`, `HNS_MDIO`, `HNS`, `HNS_DSAF`, `HNS_ENET`, `HNS3`, `HNS3_HCLGE`, `HNS3_DCB`, `HNS3_HCLGEVF`, `HNS3_ENET`, and `HIBMCGE`.

## Control Flow
Kconfig gates driver visibility first by vendor, then by architecture/compile-test for older ARM/ARM64 platform drivers. HNS3 sub-options are nested under `HNS3`. `HIBMCGE` is outside the ARM-only block and depends on PCI/MSI.

## Dependencies
Selects or depends on subsystems such as `PHYLIB`, `RESET_CONTROLLER`, `MFD_SYSCON`, `HNS_MDIO`, `NET_DEVLINK`, `PAGE_POOL`, `PCI_MSI`, `PTP_1588_CLOCK_OPTIONAL`, `DCB`, `DIMLIB`, `FIXED_PHY`, `MOTORCOMM_PHY`, and `REALTEK_PHY`.

## Integration Points
Controls which objects the sibling Makefiles build and which PHY, MDIO, PCI, and network framework pieces are pulled into kernel configurations.

## Risks
Incorrect dependencies can expose unbuildable drivers on unsupported platforms or omit required PHY/page-pool support. `select` statements can force subsystems into configurations that have their own hidden prerequisites.

## Test/Build Signals
Signals include `olddefconfig`/`allyesconfig` success, compile-test coverage for ARM/ARM64 drivers, and HIBMCGE building as module or built-in when PCI/MSI and selected PHY drivers are present.
