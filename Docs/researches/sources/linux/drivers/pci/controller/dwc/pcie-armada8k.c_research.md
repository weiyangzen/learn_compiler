# Research: sources/linux/drivers/pci/controller/dwc/pcie-armada8k.c

## Purpose
This file is the Marvell Armada-8K DesignWare PCIe root-complex glue driver. It manages Armada-specific clocks, optional PHY lanes, vendor registers for LTSSM and device type, AXI cache/domain attributes, and controller-latched INTx cause cleanup.

## Important APIs/Data Structures
`struct armada8k_pcie` stores a DWC pointer, main and register clocks, up to four PHY handles, and detected PHY count. `dw_pcie_ops` supplies `.link_up` and `.start_link`; `armada8k_pcie_host_ops` supplies `.init`.

Important vendor registers live at offset `0x8000` from DBI, including global control/status, INT cause/mask, ARCACHE/AWCACHE, and ARUSER/AWUSER fields.

## Control Flow
`armada8k_pcie_probe()` allocates driver and DWC state, enables the unnamed clock and optional `"reg"` clock, maps the `"ctrl"` resource as DBI, discovers and powers PHY lanes, stores drvdata, and calls `armada8k_add_pcie_port()`.

`armada8k_add_pcie_port()` obtains the platform IRQ, requests `armada8k_pcie_irq_handler()`, sets host ops, and invokes `dw_pcie_host_init()`. `armada8k_pcie_host_init()` disables LTSSM when no link is already present, programs RC device type, writes AXI cache attributes, sets AXI user domain to outer-shareable, and enables INT A-D masks. `armada8k_pcie_start_link()` sets the LTSSM enable bit.

## Dependencies
The driver depends on clock, PHY, IRQ, OF, platform resources, and the DWC host APIs. It supports `"marvell,armada8k-pcie"` and has compatibility behavior for old bindings without PHY handles.

## Integration Points
The generic DWC core handles host bridge allocation, MSI, iATU, RC setup, link wait, and debugfs. Armada-specific link detection is used by `dw_pcie_link_up()`, and the shared IRQ handler simply clears controller-latched INTx cause bits because device drivers handle the actual interrupts.

## Risks
`armada8k_pcie_enable_phys()` iterates over `ARMADA8K_PCIE_MAX_LANES` rather than only discovered PHYs, relying on PHY helpers tolerating NULLs. Probe cleanup disables clocks and PHYs on failures, but there is no remove path. The driver warns, rather than fails, when no PHY exists for old bindings. Incorrect AXI cache/domain programming can affect DMA coherency.

## Test/Build Signals
Build with Armada DWC host support and PHY framework enabled. Runtime signals include clock enable success, optional `"reg"` clock handling, PHY mode set with detected lane count, global status showing both PHY and RDLH link-up, INT cause register being cleared under interrupt load, and normal DWC host enumeration.
