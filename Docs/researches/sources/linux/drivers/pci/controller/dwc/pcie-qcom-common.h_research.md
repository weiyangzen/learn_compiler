# Research: sources/linux/drivers/pci/controller/dwc/pcie-qcom-common.h

## Purpose
This header declares the shared Qualcomm DesignWare PCIe tuning helpers implemented in `pcie-qcom-common.c`. It is intentionally small and isolates common Qualcomm equalization and lane-margining APIs from the larger Root Complex and Endpoint drivers.

## Important APIs/data structures
The header forward-declares `struct dw_pcie` and declares `qcom_pcie_common_set_equalization()` and `qcom_pcie_common_set_16gt_lane_margining()`. It has only a conventional include guard and no data definitions of its own.

## Control flow
There is no runtime control flow in this header. Compile-time flow is that Qualcomm RC/EP source files include it, then call the declared helpers after DWC DBI access is available and before or during link training.

## Dependencies
The header depends only on the DWC controller type name. The implementation side depends on `pcie-designware.h`, while users must already have a valid initialized `struct dw_pcie`.

## Integration points
`pcie-qcom.c` and `pcie-qcom-ep.c` are the direct integration points in this file set. They use this header to share common tuning without duplicating register programming sequences.

## Risks
Because this file exposes only declarations, the main risk is API drift between the header and implementation or calling the helpers before DBI registers are accessible. Any future helper added here should preserve the Qualcomm-only scope.

## Test/build signals
Build signals are successful compilation of both Qualcomm RC and EP drivers against these prototypes and successful linking against the GPL-exported helper symbols. Runtime behavior is validated through the callers' link-training and Gen4 margining results.
