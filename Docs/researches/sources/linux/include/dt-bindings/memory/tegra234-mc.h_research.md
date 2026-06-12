# Research: sources/linux/include/dt-bindings/memory/tegra234-mc.h

## Purpose
Defines Tegra234 memory-controller device-tree numeric identifiers, including SMMU stream IDs and memory client IDs used by Tegra234 platform descriptions.

## Important APIs/Data Structures
Important definitions include special stream IDs such as `TEGRA234_SID_INVALID` and `TEGRA234_SID_PASSTHROUGH`, ISO/NISO stream identifiers for display, VI, PCIe, UFS, XUSB, EQOS, host1x, accelerator, and virtual-function clients, plus many `TEGRA234_MEMORY_CLIENT_*` IDs for memory-controller accounting and fault reporting.

## Control Flow
There is no executable control flow. DTS or driver code includes the header, expands the selected macro into an integer cell, and the Tegra memory-controller or SMMU-facing code interprets that value as a hardware SID or memory-client index.

## Dependencies
The header is self-contained apart from C preprocessor include guards. Semantically it depends on the Tegra234 memory-controller and SMMU register layout documented by NVIDIA hardware.

## Integration Points
Integration occurs through Tegra234 device trees, IOMMU stream-id properties, memory-client tables, and diagnostics that decode memory-controller faults back to clients.

## Risks
The values are ABI-like DT constants: renumbering or reusing gaps can break existing device trees. ISO, NISO0, NISO1, shared, and VM-specific identifiers overlap in local numeric ranges, so consumers must apply them in the right context.

## Test/Build Signals
Build signals are preprocessor success for DTS/C users and dtbs_check compatibility with bindings that reference these constants. Runtime signals include correct SMMU attachment, memory-client fault decoding, and absence of unexplained MC/IOMMU stream-id faults on Tegra234 boards.
