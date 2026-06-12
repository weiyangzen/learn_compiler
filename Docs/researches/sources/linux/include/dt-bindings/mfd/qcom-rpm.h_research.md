# Research: sources/linux/include/dt-bindings/mfd/qcom-rpm.h

## Purpose
Defines Qualcomm RPM resource identifiers and regulator force-mode constants for device-tree users.

## Important APIs/Data Structures
The main API is the `QCOM_RPM_*` resource ID list covering fabrics, clocks, PMIC regulators for multiple PMIC families, switches, GPIO-like controls, and voltage-corner resources. It also defines `QCOM_RPM_FORCE_MODE_*` values for regulator operating modes.

## Control Flow
No code runs in the header. RPM regulator/clock/interconnect style DTS nodes use the IDs, and Qualcomm RPM drivers map those numbers to resource records sent to the remote power manager.

## Dependencies
Self-contained; values are part of the Qualcomm RPM binding ABI and correspond to firmware-visible resource numbers.

## Integration Points
Integrated by Qualcomm platform DTS files, RPM MFD providers, regulator drivers, fabric/clock resources, and power-management paths.

## Risks
The resource namespace is large and heterogeneous. Accidentally selecting a regulator ID for the wrong PMIC family may still compile but send requests to an invalid or unrelated RPM resource.

## Test/Build Signals
Signals include dtbs_check, successful RPM resource registration, regulator and clock lookups, and firmware accepting votes without timeout or invalid-resource errors.
