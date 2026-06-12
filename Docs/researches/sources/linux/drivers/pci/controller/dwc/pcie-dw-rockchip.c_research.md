# Research: sources/linux/drivers/pci/controller/dwc/pcie-dw-rockchip.c

## Purpose
This file implements the Rockchip DesignWare PCIe glue driver for RK3568 Root Complex mode and RK3568/RK3588 Endpoint mode. It handles APB-side mode selection, LTSSM control, legacy INTx routing, PHY/clocks/resets, endpoint feature reporting, and Rockchip-specific link-state tracing.

## Important APIs/data structures
`struct rockchip_pcie` embeds `struct dw_pcie` and stores APB registers, PHY, bulk clocks, reset controls, optional PERST GPIO, legacy IRQ domain, SoC match data, CLKREQ support, and delayed trace work. `struct rockchip_pcie_of_data` selects RC or EP mode and endpoint capability data. Important callbacks are `rockchip_pcie_start_link()`, `rockchip_pcie_stop_link()`, `rockchip_pcie_link_up()`, `rockchip_pcie_get_ltssm()`, `rockchip_pcie_host_init()`, and endpoint callbacks in `rockchip_pcie_ep_ops`.

## Control flow
Probe allocates state, sets DWC callbacks, overrides N_FTS values, maps APB registers, gets reset GPIO/reset lines, enables optional 3.3V regulator, powers the PHY, deasserts resets, enables clocks, then configures either RC or EP mode. RC mode enables enhanced LTSSM control, writes mode bits, installs host ops, and calls `dw_pcie_host_init()`. EP mode requests the system IRQ, enables delayed LTSSM after hot reset/link-down reset, initializes endpoint controller/registers, notifies EPC readiness, and unmasks link-change events.

Link start asserts endpoint reset, enables LTSSM, starts optional LTSSM trace work, then releases PERST after the required delay. Host init creates an INTx IRQ domain, chains the legacy IRQ, configures L1SS/CLKREQ and L0s capability, and clears bogus Root Port BAR0/BAR1.

## Dependencies
The driver depends on DWC core APIs, Linux PHY, clocks, resets, regulators, GPIO descriptors, IRQ domains, chained IRQ handlers, DT match data, PCI endpoint controller helpers, and optional tracing.

## Integration points
Compatible strings are `rockchip,rk3568-pcie`, `rockchip,rk3568-pcie-ep`, and `rockchip,rk3588-pcie-ep`. It integrates with DWC host/EP cores, the PCI endpoint framework, tracepoints for LTSSM state transitions, and DT child `legacy-interrupt-controller` nodes.

## Risks
RK3588 endpoint mode hides broken ATS capability because ATS invalidations do not complete. BAR4 is reserved on RK3588 because it exposes internal ATU/DMA port logic. CLKREQ and L1SS behavior depends on correct DT wiring. The trace FIFO logic assumes repeated states mark invalid FIFO tail entries.

## Test/build signals
Build signals are `builtin_platform_driver(rockchip_pcie_driver)` and Kconfig-gated host/EP paths. Runtime signals include successful PHY/clock/reset setup, INTx domain creation, endpoint linkup/linkdown notifications, working MSI/MSI-X/INTx raising in EP mode, and link-up status from APB LTSSM registers.
