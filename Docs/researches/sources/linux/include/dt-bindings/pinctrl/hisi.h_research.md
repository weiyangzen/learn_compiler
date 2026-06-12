# Research: sources/linux/include/dt-bindings/pinctrl/hisi.h

## Purpose
Defines HiSilicon pinctrl mux, pull, and drive-strength constants.

## Important APIs/Data Structures
The header provides mux modes M0-M7, pull masks and states, multiple drive-strength families encoded in bits 4 and above, and additional hi3660 drive tables.

## Control Flow
DTS pin configuration values select mux and electrical settings; HiSilicon pinctrl drivers interpret the chosen drive family according to the pin bank or SoC variant.

## Dependencies
Self-contained; values encode HiSilicon iomg/iocg register fields.

## Integration Points
Integrated by HiSilicon SoC DTS pin states for GPIO and peripheral functions.

## Risks
Several drive families reuse the same bit positions with different mA meanings. The correct family must be chosen for the specific pin/controller variant.

## Test/Build Signals
Signals include pinctrl probe, configured pull/drive settings, and stable peripheral electrical behavior on the target HiSilicon board.
