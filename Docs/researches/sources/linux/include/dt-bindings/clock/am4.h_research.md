# Research: sources/linux/include/dt-bindings/clock/am4.h

## Purpose
Defines device-tree clock ID constants for the TI AM4 clockctrl clock controller.

## Important APIs/Data Structures
Macros define offset-to-index helpers and module clockctrl indexes for l3s TSC, wakeup, MPU, GFX, RTC, l3, l3s, PRUSS, l4ls, EMIF, DSS, and CPSW domains.

## Control Flow
DTS clockctrl entries use the index macros; TI clock drivers use the numeric values to address AM4 module clock-control registers.

## Dependencies
Self-contained device-tree binding constants; consumers are DTS files and the matching clock provider driver that interprets the numeric IDs.

## Integration Points
Integrates TI AM4 clockctrl DT clock references with the common clock framework provider for that SoC or clock block.

## Risks
The IDs are derived from hardware register offsets and are binding ABI. Copying AM3 values into AM4 contexts would select the wrong domain/register.

## Test/Build Signals
Build signals are DTS inclusion; runtime signals include correct AM4 module clock enable/disable and idle behavior.
