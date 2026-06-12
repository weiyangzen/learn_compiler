# Research: sources/linux/include/dt-bindings/phy/phy-am654-serdes.h

## Purpose
Defines AM654 SERDES reference-clock selector constants.

## Important APIs/Data Structures
The constants identify CMU, left/output, and right/output reference clock inputs for AM654 SERDES.

## Control Flow
DTS selects a reference clock by ID; the SERDES driver uses it to choose the input clock path during PHY initialization.

## Dependencies
Self-contained; values correspond to AM654 SERDES clock selection hardware.

## Integration Points
Used by TI AM654 SERDES PHY nodes and lane/protocol configuration.

## Risks
Clock-source IDs are not frequencies; pairing them with the wrong board clock wiring can leave SERDES lanes unable to lock.

## Test/Build Signals
Signals include PHY probe success, PLL lock, and working PCIe/USB/SGMII or other SERDES protocols using the selected refclk.
