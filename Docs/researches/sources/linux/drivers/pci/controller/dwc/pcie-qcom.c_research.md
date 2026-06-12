# Research: sources/linux/drivers/pci/controller/dwc/pcie-qcom.c

## Purpose
This file implements Qualcomm DesignWare PCIe Root Complex support across many Qualcomm IP revisions. It provides per-revision resource acquisition, reset/clock/regulator sequencing, PHY and PERST handling for one or more Root Ports, DBI/PARF setup, SID/IOMMU translation, interconnect/OPP voting, debugfs counters, ECAM-only firmware-managed mode, suspend/resume, and PCI class fixups.

## Important APIs/data structures
`struct qcom_pcie` stores the DWC pointer, PARF and optional MHI bases, revision-specific resource union, interconnect paths, config pointer, debugfs directory, parsed port list, suspend state, and OPP mode. `struct qcom_pcie_cfg` selects a `struct qcom_pcie_ops` table and flags for no-snoop override, firmware-managed mode, and L0s disable. Revision resource structs cover clocks, resets, and regulators for IP revisions 1.0.0, 2.1.0, 2.3.2, 2.3.3, 2.4.0, 2.7.0, and 2.9.0.

## Control flow
Probe runtime-resumes the device. Firmware-managed compatibles create an ECAM host bridge with DWC MSI initialization only. Normal mode allocates state, maps PARF and optional MHI, sets OPP or interconnect votes, calls revision `get_resources`, parses Root Port child nodes for PHYs and PERST GPIOs or falls back to legacy bindings, then calls `dw_pcie_host_init()`.

Host init asserts PERST, runs revision `init`, powers PHYs, creates and powers PCI pwrctrl devices, runs revision `post_init`, clears optional L0s, removes unsupported MSI-X and DPC capabilities, deasserts PERST, and optionally programs BDF-to-SID translation. Link start applies Qualcomm equalization and optional Gen4 lane margining before enabling LTSSM through revision ops.

## Dependencies
The driver depends on DWC host/MSI/ECAM APIs, Qualcomm common helpers, Linux PHY, GPIO, clocks, resets, regulators, interconnect, OPP, runtime PM, PCI pwrctrl, CRC8, debugfs, and DT child-node parsing.

## Integration points
The match table covers APQ/IPQ/MSM/QCS/SA/SC/SDM/SDX/SM/X1E platforms. It integrates with PCI host bridge probing, firmware-managed ECAM mode, DWC Root Port hooks, pwrctrl-managed downstream devices, IOMMU `iommu-map`, and debugfs `link_transition_count` when MHI registers exist.

## Risks
The revision matrix is broad; wrong compatible-to-ops mapping can break resets, supplies, or PARF programming. Shared PERST GPIOs are explicitly unsupported while gpiolib lacks the needed non-exclusive behavior. Suspend keeps resources on when a link is active to avoid late config-space/MSI access violations. SID programming uses a CRC8 hash table and collision chaining, so malformed `iommu-map` data can break DMA isolation.

## Test/build signals
Build signals include `builtin_platform_driver(qcom_pcie_driver)` and PCI class fixup declarations. Runtime signals include successful pwrctrl device creation, PHY power-on, link training, interconnect/OPP updates based on negotiated speed/width, working ECAM firmware-managed hosts, debugfs counters, and noirq suspend/resume preserving active-device links.
