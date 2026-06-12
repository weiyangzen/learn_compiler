# Research: sources/linux/include/dt-bindings/arm/qcom,ids.h

## Purpose
Defines Qualcomm SoC and board/platform ID constants used by older Qualcomm device-tree bindings and the socinfo path.

## Important APIs/Data Structures
The header maps many `QCOM_ID_*` chipset names to Qualcomm bootloader numeric IDs, covering MSM, APQ, MDM, IPQ, SDM, SDA, SM, SC, QCM, and related families.

## Control Flow
There is no runtime code. DTS files and drivers reference symbolic IDs; after preprocessing, firmware/socinfo matching sees the numeric values.

## Dependencies
Self-contained binding header with GPL/BSD dual license.

## Integration Points
Integrates legacy `qcom,msm-id` style DT data and socinfo identifiers with readable source names.

## Risks
IDs are external firmware ABI. Renumbering or reusing values for a different SoC would break bootloader/kernel matching on affected boards.

## Test/Build Signals
Build signals are DTS preprocessing and no duplicate/missing symbols for referenced SoCs. Runtime signals include correct SoC identification by socinfo and legacy matching code.
