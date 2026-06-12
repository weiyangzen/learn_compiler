# Research: sources/linux/include/dt-bindings/mips/lantiq_rcu_gphy.h

## Purpose
Defines Lantiq RCU GPHY mode constants for MIPS device-tree bindings.

## Important APIs/Data Structures
The API consists of `GPHY_MODE_GE` for gigabit Ethernet mode and `GPHY_MODE_FE` for fast Ethernet mode.

## Control Flow
DTS selects the GPHY mode; Lantiq RCU/GPHY setup code uses the integer to configure firmware or reset-control behavior for the embedded PHY.

## Dependencies
Self-contained; tied to Lantiq SoC RCU GPHY mode semantics.

## Integration Points
Used by Lantiq MIPS board descriptions and Ethernet PHY initialization paths.

## Risks
Only two modes are valid. Choosing FE versus GE incorrectly can limit link capability or load unsuitable PHY firmware.

## Test/Build Signals
Signals include DT validation and Ethernet link negotiation at the expected capability after GPHY initialization.
