# Research: sources/linux/drivers/pci/controller/dwc/pcie-qcom-common.c

## Purpose
This file provides shared Qualcomm DesignWare PCIe tuning helpers used by Qualcomm Root Complex and Endpoint drivers. It programs DWC Gen3+ equalization settings across supported speeds and Gen4 16 GT/s lane margining capabilities.

## Important APIs/data structures
The exported APIs are `qcom_pcie_common_set_equalization(struct dw_pcie *pci)` and `qcom_pcie_common_set_16gt_lane_margining(struct dw_pcie *pci)`. They operate directly on DWC DBI registers and use `struct dw_pcie` fields such as `max_link_speed`, `num_lanes`, and `dev`.

## Control flow
Equalization iterates from 8.0 GT/s through the controller's maximum link speed, capped at supported PCIe speeds. For each speed it selects a rate shadow in `GEN3_RELATED_OFF`, clears non-compliance, programs feedback mode/direction-change parameters in `GEN3_EQ_FB_MODE_DIR_CHANGE_OFF`, and clears selected fields in `GEN3_EQ_CONTROL_OFF`.

Lane margining writes maximum voltage/timing offsets and step counts to `GEN4_LANE_MARGINING_1_OFF`, then advertises voltage support, independent sampling/reporting behavior, lane count, and sample rates in `GEN4_LANE_MARGINING_2_OFF`.

## Dependencies
The file depends on Linux PCI speed helpers, DWC DBI accessors, DWC Gen3/Gen4 register definitions from `pcie-designware.h`, bitfield helpers, and the local Qualcomm common header.

## Integration points
Both `pcie-qcom.c` and `pcie-qcom-ep.c` call these helpers during link startup or endpoint PERST deassertion. The functions are exported with `EXPORT_SYMBOL_GPL`, allowing separate Qualcomm DWC modules to share the same tuning implementation.

## Risks
These writes tune hardware equalization behavior and may be sensitive to IP revision. The helper warns and stops if speeds beyond 32 GT/s are requested. Lane margining uses `pci->num_lanes`; incorrect lane discovery can advertise an invalid lane count.

## Test/build signals
Build signals include successful symbol export and inclusion by Qualcomm RC/EP drivers. Runtime signals include stable Gen3/Gen4 link training, no unsupported-speed warning, and correct 16 GT/s lane-margining capability fields visible in config space when max speed is Gen4.
