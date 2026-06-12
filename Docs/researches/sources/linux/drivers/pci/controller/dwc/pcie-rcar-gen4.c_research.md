# Research: sources/linux/drivers/pci/controller/dwc/pcie-rcar-gen4.c

## Purpose
This file implements Renesas R-Car Gen4 DesignWare PCIe support in Root Complex and Endpoint modes. It handles common reset/clock/runtime-PM sequencing, Renesas app and PHY register programming, link training and speed-change retries, R-Car V4H PHY firmware download, MSI/DMA interrupt enables, endpoint feature reporting, and function-specific DBI offsets.

## Important APIs/data structures
`struct rcar_gen4_pcie` embeds `struct dw_pcie` and stores app/PHY MMIO bases, platform device, and driver data. `struct rcar_gen4_pcie_drvdata` selects RC or EP mode plus optional common init and LTSSM-control callbacks. Key APIs are `rcar_gen4_pcie_common_init()`, `rcar_gen4_pcie_start_link()`, `rcar_gen4_pcie_speed_change()`, `rcar_gen4_pcie_ltssm_control()`, `rcar_gen4_pcie_download_phy_firmware()`, `rcar_gen4_pcie_host_init()`, and endpoint ops in `pcie_ep_ops`.

## Control flow
Probe allocates state, maps `phy` and `app` resources, enables runtime PM, then dispatches to RC or EP setup by match data. Common init enables core clocks, asserts/deasserts power reset with R-Car timing, programs device type and bifurcation mode, waits for reset synchronization, and runs any additional init.

RC setup sets PERST, runs common init, clears Root Port BAR0/BAR1, enables MSI wrapper interrupt, waits 100 ms, releases PERST, and calls DWC host init. EP setup runs common init in `pre_init`, enables DMA interrupts, initializes the endpoint controller/registers, and reports EPC readiness. Start-link enables LTSSM and manually triggers speed changes up to the configured maximum.

## Dependencies
The driver depends on DWC host/EP APIs, eDMA definitions, Linux firmware loader, reset controls, runtime PM, platform resources, MMIO polling, endpoint framework, and PCI constants.

## Integration points
Compatible strings distinguish `renesas,r8a779f0-pcie`, `renesas,r8a779f0-pcie-ep`, `renesas,rcar-gen4-pcie`, and `renesas,rcar-gen4-pcie-ep`. V4H-class hardware requires firmware `rcar_gen4_pcie.bin`.

## Risks
PHY programming uses datasheet “magic” offsets and firmware write polling. Missing firmware prevents affected controllers from working. Reset timing protects against asynchronous reset causing SError on DBI access. Endpoint mode does not support MSI-X raising. Speed-change retries can fail silently after breaking the loop.

## Test/build signals
Build signals include `module_platform_driver(rcar_gen4_pcie_driver)` and `MODULE_FIRMWARE`. Runtime signals include successful firmware load/download on required SoCs, runtime PM resume, common init, link-up bits in `PCIEINTSTS0`, MSI/DMA interrupt enable, endpoint EPC init, and function DBI/DBI2 offsets working for multi-function endpoint config.
