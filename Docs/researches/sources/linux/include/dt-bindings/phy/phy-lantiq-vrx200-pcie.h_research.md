# Research: sources/linux/include/dt-bindings/phy/phy-lantiq-vrx200-pcie.h

## Purpose
Defines Lantiq VRX200 PCIe PHY reference-clock mode constants.

## Important APIs/Data Structures
The constants enumerate 25 MHz, 36 MHz, and 100 MHz reference-clock modes, each with and without SSC.

## Control Flow
DTS selects a clock mode; the VRX200 PCIe PHY driver programs PLL/reference-clock setup from the selected value.

## Dependencies
This header has no include guard and is otherwise self-contained. Values depend on Lantiq VRX200 PCIe PHY PLL mode encodings.

## Integration Points
Integrated by Lantiq VRX200 PCIe PHY nodes and board clock descriptions.

## Risks
Missing include guards increase duplicate-include risk, though the file only defines identical macros. The selected frequency and SSC mode must match the actual reference clock source.

## Test/Build Signals
Signals include DT compilation, PCIe PHY PLL lock, and successful PCIe link training at runtime.
