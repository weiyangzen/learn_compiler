# Research: sources/linux/include/dt-bindings/phy/phy-qcom-qmp.h

## Purpose
Defines Qualcomm QMP PHY clock and PHY indices for USB4/USB3/DP and PCIe bindings.

## Important APIs/Data Structures
Definitions cover USB4-USB3-DP clocks (`PIPE`, DP link, DP VCO divider), USB3 and DP PHY indices, and PCIe pipe/aux clock indices.

## Control Flow
DTS clock and PHY specifiers use these IDs; QMP PHY drivers expose the corresponding clock or PHY provider slots to consumers.

## Dependencies
Self-contained; values are provider-index contracts for Qualcomm QMP PHY instances.

## Integration Points
Integrated by Qualcomm QMP PHY nodes, USB, DisplayPort, and PCIe consumers.

## Risks
The same numeric IDs are reused in different provider contexts. Consumers must use the constants with the matching QMP instance and cell type.

## Test/Build Signals
Signals include successful provider registration, clock/PHY lookup by USB/DP/PCIe drivers, and working link bring-up.
