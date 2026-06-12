# Research: sources/linux/include/linux/stmmac.h

## Purpose
This header defines platform data and configuration structures for the Synopsys DesignWare Ethernet MAC (`stmmac`) driver.

## Important APIs/Data Structures
Important structures include `stmmac_mdio_bus_data`, `stmmac_dma_cfg`, `stmmac_axi`, `stmmac_rxq_cfg`, `stmmac_txq_cfg`, `stmmac_safety_feature_cfg`, `dwmac4_addrs`, and `plat_stmmacenet_data`. Important constants describe queue limits, checksum offload types, CSR/MDIO clock dividers, MTL scheduling modes, AXI burst lengths, DWMAC core types, and platform flags such as `STMMAC_FLAG_TSO_EN`.

## Control Flow
Platform code or firmware parsing fills `plat_stmmacenet_data`. The stmmac driver consumes it during probe to configure MDIO, DMA, AXI, queues, clocks, resets, PHY/PCS/phylink, PTP, safety features, MSI vectors, and platform callback hooks. Later lifecycle callbacks handle init, exit, suspend, resume, MAC setup, clock toggling, SerDes, and PCS selection.

## Dependencies
It depends on platform devices, phylink types, clock/reset structures, network device structures, timekeeping types, and platform-specific private data.

## Integration Points
This file is the contract between SoC glue code, device-tree/ACPI parsing, phylink, MDIO, DMA configuration, PTP timestamping, PCS/SerDes handling, and the core stmmac network driver.

## Risks
Risks include queue-count overflow beyond `MTL_MAX_*`, inconsistent PHY interface selection, invalid clock divider or DMA burst configuration, callback lifetime issues around `bsp_priv`, and platform flags that conflict with hardware capabilities.

## Test/Build Signals
Signals include stmmac platform builds, probe on GMAC/GMAC4/XGMAC variants, MDIO/PHY link tests, multi-queue traffic, PTP timestamp tests, suspend/resume, reset/clock sequencing, and safety/MSI feature coverage.
