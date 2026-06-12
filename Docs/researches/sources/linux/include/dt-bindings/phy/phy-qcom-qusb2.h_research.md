# Research: sources/linux/include/dt-bindings/phy/phy-qcom-qusb2.h

## Purpose
Defines Qualcomm QUSB2 PHY tuning constants for HSTX trim and pre-emphasis.

## Important APIs/Data Structures
The API includes high-speed transmit current trim values from 24.0 mA down to 15.0 mA, pre-emphasis percentages, and pre-emphasis width selectors.

## Control Flow
DTS PHY tuning properties expand to these values; the QUSB2 PHY driver writes the corresponding tuning registers during initialization.

## Dependencies
Self-contained; values mirror QUSB2 v2 PHY tuning bitfields.

## Integration Points
Integrated by Qualcomm USB2 PHY nodes where board-specific signal integrity requires tuning.

## Risks
These constants tune analog behavior. Incorrect values can produce intermittent USB failures rather than immediate probe errors.

## Test/Build Signals
Signals include DT validation, USB2 PHY probe, device enumeration at high speed, and reliable operation across cable and power states.
