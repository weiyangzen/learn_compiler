# Research: sources/linux/include/linux/sxgbe_platform.h

## Purpose
This header defines platform data for the Samsung Exynos SXGBE 10G Ethernet controller driver.

## Important APIs/Data Structures
Important definitions are MDC clock selection constants and the platform data structures `struct sxgbe_mdio_bus_data`, `struct sxgbe_dma_cfg`, and `struct sxgbe_plat_data`. Fields describe PHY bus identity, PHY address, interface mode, MDIO IRQ data, DMA burst configuration, clock CSR selection, power-management timer support, store-and-forward/threshold DMA mode forcing, and receive interrupt watchdog settings.

## Control Flow
Platform code populates `sxgbe_plat_data` and attaches it to the platform device. The Ethernet driver reads MDIO, PHY, DMA, and clock settings during probe and configures hardware accordingly.

## Dependencies
The header depends on `linux/phy.h` for `phy_interface_t` and PHY-related declarations.

## Integration Points
It integrates board or SoC platform registration with the SXGBE network driver, MDIO bus setup, PHY configuration, and DMA engine tuning.

## Risks
Incorrect PHY address, interface type, or clock CSR selection can prevent link bring-up or MDIO access. The `irqs` pointer and DMA configuration are externally owned platform data, so lifetime must outlive driver probe/use.

## Test/Build Signals
Build signals include SXGBE driver and platform code compilation. Runtime signals include successful probe, MDIO scan, PHY link negotiation, DMA transmit/receive operation, and correct interrupt behavior.
