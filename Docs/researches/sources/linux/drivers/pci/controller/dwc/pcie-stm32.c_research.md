# Research: sources/linux/drivers/pci/controller/dwc/pcie-stm32.c

## Purpose
This file implements the STM32MP25 PCIe root-complex driver on top of the DesignWare host framework. It selects RC mode in STM32 syscfg, manages PERST#, PHY, clock, wake GPIO, runtime PM, and noirq suspend/resume sequencing.

## Important APIs and Data Structures
`struct stm32_pcie` embeds `struct dw_pcie` and carries syscfg regmap, reset, PHY, clock, optional PERST GPIO, and optional wake GPIO. `dw_pcie_ops` provides `.start_link` and `.stop_link` by toggling `STM32MP25_PCIECR_LTSSM_EN`. `stm32_pcie_host_ops` is present for the host framework but has no STM32-specific callbacks. The suspend/resume callbacks are grouped in `stm32_pcie_pm_ops`.

## Control Flow
Probe allocates state, configures DesignWare ops, resolves syscfg, clock, reset, child-node PHY, optional reset GPIO, and optional wake GPIO. `stm32_add_pcie_port()` sets PHY mode, initializes the PHY, selects RC mode, deasserts PERST# after PCIe timing delays, and configures wake IRQ if present. Probe then pulses the controller reset, enables the core clock, marks runtime PM active, and calls `dw_pcie_host_init()`. Link start/stop only manipulates the LTSSM enable bit. Remove deinitializes the host, disables the clock, asserts PERST#, exits the PHY, clears wakeup, and drops runtime PM.

## Dependencies
The file depends on DesignWare host support, STM32 syscfg/regmap, GPIO descriptors, pinctrl PM states, wake IRQ helpers, runtime PM, reset, clock, PHY, and shared PCI timing definitions. It includes `../../pci.h` for PCI core integration.

## Integration Points
It binds to `st,stm32mp25-pcie-rc`. The child root-port node supplies PHY and optional reset/wake GPIOs. The generic DesignWare host layer performs bridge setup, resource windows, MSI, and enumeration, while this file provides SoC-specific power, reset, and LTSSM control.

## Risks
The driver assumes an available child node when parsing the port; missing or malformed child resources prevent probe. Suspend/resume ordering is sensitive because DBI access requires pinctrl init state and a clock that may be gated by CLKREQ#. Optional PERST# means some boards rely on external reset behavior. Wake GPIO configuration uses a falling-edge dedicated wake IRQ and must match board wiring.

## Test and Build Signals
Build signals include successful compilation with `CONFIG_PCIE_DW_HOST`, PM, GPIO, pinctrl, and STM32 syscfg support. Runtime signals include `dw_pcie_host_init()` success, endpoint enumeration after PERST# release, wake IRQ setup when a wake GPIO exists, and clean suspend/resume through `dw_pcie_suspend_noirq()` and `dw_pcie_resume_noirq()`.
