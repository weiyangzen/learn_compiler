# Research: sources/linux/drivers/pci/controller/dwc/pcie-stm32-ep.c

## Purpose
This file implements the STM32MP25 PCIe endpoint controller using the DesignWare endpoint framework. It reacts to host-driven PERST#, controls endpoint mode and LTSSM through STM32 syscfg, initializes resources when PERST# is deasserted, and exposes INTx/MSI raising to endpoint functions.

## Important APIs and Data Structures
`struct stm32_pcie` embeds `struct dw_pcie` and stores the syscfg regmap, reset, PHY, clock, PERST GPIO, and PERST IRQ. `stm32_pcie_ep_ops` provides `.raise_irq` and `.get_features`. `stm32_pcie_epc_features` advertises common DWC endpoint features, MSI support, and 64 KiB alignment. Shared STM32 register constants and `to_stm32_pcie()` come from `pcie-stm32.h`.

## Control Flow
Probe allocates state, resolves the STM32MP25 syscfg regmap, PHY, clock, reset, and reset GPIO, sets the PHY to PCIe mode, enables runtime PM, maps the PERST GPIO to an IRQ with `IRQ_NOAUTOEN`, requests a threaded IRQ, and calls `stm32_add_pcie_ep()`. Endpoint setup selects EP mode in `SYSCFG_PCIECR`, pulses reset, initializes the DWC endpoint core, and enables PHY/clock resources. `start_link()` enables PERST IRQ delivery. The PERST IRQ thread reads the GPIO: assertion disables LTSSM, notifies EPC deinit, disables resources, and runtime-suspends; deassertion resumes PM, enables resources, reinitializes endpoint registers because PHY init reset DBI state, sends EPC init notification, and enables LTSSM.

## Dependencies
The driver depends on the DesignWare endpoint library, PCI endpoint controller APIs, runtime PM, syscon/regmap, GPIO descriptors, reset, clock, PHY, and the shared STM32 header. The syscfg compatible string is fixed to `st,stm32mp25-syscfg`.

## Integration Points
It binds to `st,stm32mp25-pcie-ep`. Endpoint functions interact with it through the generic EPC core, while DesignWare calls the start/stop and endpoint ops. The host-facing integration point is the reset GPIO, which controls when the endpoint is allowed to initialize and train.

## Risks
Resource state is tightly coupled to PERST# edges; missed or incorrectly typed GPIO interrupts can leave the endpoint initialized while reset is asserted or uninitialized after deassertion. `stm32_pcie_ep_raise_irq()` supports INTx and MSI only, so MSI-X requests fail. DBI register reinitialization after PHY reset is mandatory and is a likely regression point if endpoint setup ordering changes.

## Test and Build Signals
Build coverage requires endpoint PCI support, DesignWare endpoint support, GPIO, PM runtime, and STM32 syscfg definitions. Runtime signals include successful PERST IRQ request, `dw_pcie_ep_init()` and `dw_pcie_ep_init_registers()` success, EPC init/deinit notifications on host reset transitions, and successful INTx/MSI delivery from endpoint function drivers.
