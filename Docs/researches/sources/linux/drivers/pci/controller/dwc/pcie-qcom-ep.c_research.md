# Research: sources/linux/drivers/pci/controller/dwc/pcie-qcom-ep.c

## Purpose
This file implements the Qualcomm DesignWare PCIe Endpoint controller driver. It manages PERST-driven endpoint bring-up/shutdown, Qualcomm PARF/ELBI programming, clocks/resets/PHY/interconnect resources, MHI MMIO exposure, endpoint interrupt raising, global link/power events, and debugfs link-state counters.

## Important APIs/data structures
`struct qcom_pcie_ep` embeds `struct dw_pcie` and stores PARF/MMIO/DBI resources, optional PERST syscon, core reset, reset and wake GPIOs, PHY, debugfs directory, interconnect path, clocks, config data, link status, and global/PERST IRQs. `struct qcom_pcie_ep_cfg` advertises HDMA support, no-snoop override, MHI parity masking, and firmware-managed mode. Key APIs are `qcom_pcie_perst_deassert()`, `qcom_pcie_perst_assert()`, `qcom_pcie_ep_global_irq_thread()`, `qcom_pcie_ep_perst_irq_thread()`, and `qcom_pcie_ep_raise_irq()`.

## Control flow
Probe configures DWC endpoint ops, applies HDMA eDMA settings for selected SoCs, enables runtime PM, maps PARF/DBI/MMIO and optional PERST syscon, gets GPIOs and resources unless firmware-managed, initializes the endpoint controller, requests global and PERST threaded IRQs, runtime-suspends the device, and creates debugfs.

PERST deassert resumes runtime PM, enables resources, cleans old endpoint state, toggles WAKE, delatches PERST syscon bits, configures endpoint mode, power management, AXI/MHI behavior, debug interrupts, link latencies, equalization, optional Gen4 lane margining, MHI base, and no-snoop override, then initializes endpoint registers, notifies EPC readiness, and enables LTSSM. PERST assert disables resources and marks link disabled.

## Dependencies
The driver depends on DWC endpoint APIs, Qualcomm common tuning helpers, clocks, resets, GPIOs, PHY, interconnect, regmap/syscon, runtime PM, debugfs, threaded IRQs, and PCI endpoint controller notifications.

## Integration points
Compatible strings include `qcom,sdx55-pcie-ep`, `qcom,sm8450-pcie-ep`, `qcom,sa8775p-pcie-ep`, `qcom,sa8255p-pcie-ep`, and `qcom,sar2130p-pcie-ep`. It notifies endpoint functions through EPC linkup/linkdown and bus-master-enable events.

## Risks
PERST IRQ polarity is toggled after each event and must remain synchronized with GPIO state. Firmware-managed mode skips resource control, so assumptions differ by SoC. The driver handles only INTx and MSI raising, not MSI-X. Incorrect MHI base or no-snoop override settings can break modem/accelerator endpoint operation.

## Test/build signals
Build signals include `builtin_platform_driver(qcom_pcie_ep_driver)` and OF module table. Runtime signals include PERST IRQ handling, successful endpoint register initialization after host PERST deassertion, linkup/linkdown EPC notifications, bus-master-enable notification, debugfs `link_transition_count`, and working MSI/INTx endpoint interrupts.
