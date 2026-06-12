# Research: sources/linux/include/dt-bindings/reset/xlnx-zynqmp-resets.h

## Purpose
Defines device-tree reset identifiers for Xilinx ZynqMP reset IDs. These numeric constants are consumed by DTS reset specifiers and reset-controller drivers as a stable binding contract.

## Important APIs/data structures
The public API is 120 preprocessor constants. Main namespaces are `ZYNQMP_RESET`; representative constants are `ZYNQMP_RESET_PCIE_CFG`, `ZYNQMP_RESET_PCIE_BRIDGE`, `ZYNQMP_RESET_PCIE_CTRL`, `ZYNQMP_RESET_DP`, `ZYNQMP_RESET_SWDT_CRF`, `ZYNQMP_RESET_AFI_FM5`, `ZYNQMP_RESET_AFI_FM4`, `ZYNQMP_RESET_AFI_FM3`, `ZYNQMP_RESET_AFI_FM2`, `ZYNQMP_RESET_AFI_FM1`, `ZYNQMP_RESET_AFI_FM0`, `ZYNQMP_RESET_GDMA`, `ZYNQMP_RESET_GPU_PP1`, `ZYNQMP_RESET_GPU_PP0`. There are no C structs or callable functions.

## Control flow
There is no executable control flow. The constants are selected in DTS or included driver code, compiled into numeric cells, and interpreted by the matching subsystem driver at probe or configuration time.

## Dependencies
Self-contained preprocessor header with only include guards and macro definitions; no runtime library or kernel object dependency is introduced by including it.

## Integration points
Integrated through `resets` and reset-controller provider cells in device trees; reset-controller drivers must keep their internal reset arrays aligned with these exported IDs.

## Risks
The numeric assignments are part of the device-tree ABI. Renumbering, reusing, or deleting constants can break existing DTS blobs; adding values must preserve existing IDs and driver table alignment.

## Test/build signals
Build signals are successful preprocessing by DTS and C consumers, with undefined-macro errors catching missing includes or misspelled constants. Runtime signals are provider-driver probe success and correct hardware behavior when the referenced IDs are exercised.
