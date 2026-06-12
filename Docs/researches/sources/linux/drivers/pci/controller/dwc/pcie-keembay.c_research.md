# Research: sources/linux/drivers/pci/controller/dwc/pcie-keembay.c

## Purpose
This file implements the Intel Keem Bay DesignWare PCIe controller in Root Complex and Endpoint modes. It controls APB-side device type, reset, LTSSM, link status, clocks, internal PLL, MSI interrupt clearing, and endpoint IRQ capability.

## Important APIs/data structures
`struct keembay_pcie` embeds `struct dw_pcie`, stores APB MMIO, selected mode, master/aux clocks, and reset GPIO. `struct keembay_pcie_of_data` selects RC or EP mode. Important callbacks are `keembay_pcie_start_link()`, `keembay_pcie_stop_link()`, `keembay_pcie_link_up()`, `keembay_pcie_ep_init()`, `keembay_pcie_ep_raise_irq()`, and `keembay_pcie_add_pcie_port()`.

## Control flow
Probe maps APB registers, stores the mode from match data, and branches. RC mode sets DWC host ops, disables default MSI IRQ use, installs a chained IRQ handler for the platform `pcie` IRQ, gets reset GPIO and clocks, sets PHY SRAM bypass, selects host device type, initializes the low-jitter PLL, releases controller reset and endpoint PERST, calls `dw_pcie_host_init()`, and enables MSI interrupt delivery. EP mode assigns endpoint ops, initializes the endpoint controller and DWC endpoint registers, then notifies EPC readiness.

Link start is a no-op in EP mode. In RC mode it disables LTSSM, waits for PHY MPLLA lock, and enables LTSSM. The MSI chained handler calls `dw_handle_msi_irq()` and writes status bits back to clear the Keem Bay-specific wrapper interrupt.

## Dependencies
The driver depends on DWC host/EP APIs, Linux clocks, GPIO descriptors, chained IRQ handlers, platform resources, MMIO polling, PCI endpoint controller helpers, and DT match data.

## Integration points
Compatible strings are `intel,keembay-pcie` and `intel,keembay-pcie-ep`. Endpoint features advertise MSI/MSI-X, 16 KiB alignment, dynamic/subrange inbound mapping, and 64-bit BAR0/2/4. INTx is explicitly unsupported for endpoint IRQ raising.

## Risks
MSI status clearing requires wrapper-specific write-one behavior; missing the chained handler would leave interrupts stuck. PLL and MPLLA polling timeouts block link training. RC and EP mode share one driver, so Kconfig mode guards must match DT compatibles.

## Test/build signals
Build signals include `builtin_platform_driver(keembay_pcie_driver)`. Runtime signals include locked low-jitter PLL, MPLLA lock, DWC host init success, MSI interrupt handling through `MSI_CTRL_INT`, endpoint EPC initialization, and link status from SMLH/RDLH APB bits.
