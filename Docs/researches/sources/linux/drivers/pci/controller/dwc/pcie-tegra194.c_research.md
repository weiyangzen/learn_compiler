# Research: sources/linux/drivers/pci/controller/dwc/pcie-tegra194.c

## Purpose
This file is the main NVIDIA Tegra194/Tegra234 DesignWare PCIe controller driver. It supports both root-complex and endpoint modes, APPL register programming, BPMP firmware coordination, PHY/clock/reset/regulator sequencing, ASPM/debugfs support, interrupt handling, endpoint PERST# handling, and system suspend/resume.

## Important APIs and Data Structures
`struct tegra_pcie_dw` is the central per-controller state: it embeds `struct dw_pcie`, APPL/ATU resources, clocks, resets, BPMP handle, SoC data, PHY array, regulators, interconnect path, endpoint GPIO/IRQ state, and quirk flags. `struct tegra_pcie_dw_of_data` selects Tegra194/Tegra234 version, RC or EP mode, and hardware workaround flags. Major operation tables include `tegra_dw_pcie_ops`, `tegra_pcie_dw_host_ops`, `pcie_ep_ops`, and `tegra_pcie_dw_pm_ops`.

## Control Flow
Probe reads OF match data, parses DT properties and PHY names, gets slot and controller regulators, clocks, APPL and ATU resources, resets, BPMP, IRQ, and interconnect path. In RC mode it requests the APPL IRQ, configures runtime PM and pinctrl, powers the controller through BPMP/regulators/clocks/resets/PHYs, initializes the DesignWare host, starts link training with retry logic that can disable DLF, records link state, and creates ASPM debugfs if available. In EP mode it requests APPL and PERST# IRQs, initializes the endpoint core, and waits for PERST# deassertion; the PERST# handler powers and configures the endpoint, initializes DWC endpoint registers, notifies EPC init/deinit, and toggles LTSSM.

## Dependencies
The driver depends on DesignWare host and endpoint frameworks, Tegra BPMP firmware APIs, interconnect bandwidth APIs, GPIO, PHY, pinctrl, PM runtime, regulators, resets, clocks, debugfs, AER/ASPM conditionals, and many PCI capability helpers. It also includes shared PCI core definitions from `../../pci.h`.

## Integration Points
OF compatibles map to RC and EP data for `nvidia,tegra194-pcie`, `nvidia,tegra194-pcie-ep`, `nvidia,tegra234-pcie`, and `nvidia,tegra234-pcie-ep`. DesignWare calls into the link and host/endpoint ops. BPMP owns UPHY controller/PLL state. Endpoint function drivers use EPC features, IRQ raising, and linkup notification. The interconnect path is updated from negotiated link width and speed.

## Risks
This file contains many hardware workarounds: MSI-X doorbell access avoidance, SBR/surprise-down reset handling, L1SS exit fixes, LTR request fixes, L1.2 disablement, DLF retry, and flow-control updates. Reordering power or reset operations can break DBI access, link training, or endpoint PERST# recovery. RC mode may return success with no medium after `-ENOMEDIUM`, which changes remove behavior through `link_state`. Endpoint suspend is refused while enabled.

## Test and Build Signals
Build signals require Tegra SoC support, DesignWare host/endpoint support, BPMP headers, PCI endpoint APIs, and optional ASPM/debugfs paths. Runtime signals include BPMP controller state success, PHY power-on success for all lanes, `dw_pcie_host_init()` or `dw_pcie_ep_init()` success, link-up through `PCI_EXP_LNKSTA_DLLLA`, APPL interrupt handling, endpoint IRQ delivery for INTx/MSI/MSI-X, and suspend/resume without losing link state.
