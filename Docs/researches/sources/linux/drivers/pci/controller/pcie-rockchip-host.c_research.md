# Research: sources/linux/drivers/pci/controller/pcie-rockchip-host.c

## Purpose
This file implements the Rockchip RK3399 AXI PCIe root-complex host driver. It provides config-space access, link training, regulator and PHY bring-up, INTx domains, subsystem/client interrupt handlers, AXI address translation, host bridge probe/remove, and noirq suspend/resume.

## Important APIs/Data Structures
The driver uses the shared `struct rockchip_pcie` from `pcie-rockchip.h` as `pci_host_bridge` private data. Key APIs include `rockchip_pcie_ops`, `rockchip_pcie_host_init_port()`, `rockchip_pcie_cfg_atu()`, `rockchip_pcie_setup_irq()`, and the PM callbacks. IRQ state uses `rockchip->irq_domain` for four INTx lines, with `dummy_irq_chip` and chained handling.

## Control Flow
`rockchip_pcie_probe()` allocates a host bridge, marks the shared object as root-complex mode, parses DT and regulators, enables clocks/power rails, initializes and trains the port, creates the INTx domain, programs outbound/inbound ATU windows, maps the message region, requests IRQs, enables interrupts, and calls `pci_host_probe()`. Config access selects local root-port registers for root bus access and ECAM plus wrapper Type 0/Type 1 programming for downstream devices. Link bring-up drives PERST#, resets/PHY, common clock/RCB settings, Gen1 training, optional Gen2 retrain, lane power-down, vendor/class fields, and payload size.

## Dependencies
This file depends on Rockchip shared helpers (`rockchip_pcie_parse_dt()`, `rockchip_pcie_init_port()`, `rockchip_pcie_enable_clocks()`, etc.), PCI host bridge APIs, ECAM offset helpers, regulators, GPIO, PHY, IRQ domains, chained IRQ support, and OF PCI parsing.

## Integration Points
The PCI core consumes `bridge->ops = &rockchip_pcie_ops`. Device tree supplies `axi-base`, `apb-base`, clocks, resets, PHYs, regulators, interrupts named `sys`, `legacy`, and `client`, plus PCI ranges. The message region is programmed as a normal-message outbound region and used for PME turn-off during suspend.

## Risks
Config writes smaller than 32 bits to local root-port space use read-modify-write and can corrupt adjacent RW1C bits. ATU programming assumes resources are split into 1 MiB regions and can exhaust `MAX_AXI_WRAPPER_REGION_NUM`. Link checks before config access reduce but cannot eliminate races with link-down. Suspend requires the link to enter L2 after PME turn-off; failure aborts suspend and re-enables interrupts. Power/regulator unwind must stay aligned with probe ordering.

## Test/Build Signals
Build signals include Rockchip PCIe module compilation and unresolved shared helper references. Runtime signals include link training timeout, Gen2 fallback debug messages, IRQ request failures, and host probe errors. Tests should cover endpoint enumeration, memory and I/O BAR access, INTx, PME suspend/resume, lane-map behavior, and regulator/clock error paths on probe deferral.
