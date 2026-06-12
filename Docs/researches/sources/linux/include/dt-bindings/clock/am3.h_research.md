# Research: sources/linux/include/dt-bindings/clock/am3.h

## Purpose
Defines device-tree clock ID constants for the TI AM3 clockctrl clock controller.

## Important APIs/Data Structures
Macros define offset-to-index helpers and per-module clockctrl indexes for l4ls, l3s, l3, l4hs, PRUSS OCP, CPSW, LCDC, 24 MHz, wakeup, MPU, RTC, GFX, and CEFUSE domains.

## Control Flow
DTS files use the computed indexes for clockctrl nodes; TI clock code converts them back to register offsets within each clock domain.

## Dependencies
Self-contained device-tree binding constants; consumers are DTS files and the matching clock provider driver that interprets the numeric IDs.

## Integration Points
Integrates TI AM3 clockctrl DT clock references with the common clock framework provider for that SoC or clock block.

## Risks
The constants encode register offsets as binding IDs. Wrong base offsets or index math will point devices at the wrong clockctrl register.

## Test/Build Signals
Build signals are DTS preprocessing; runtime signals include AM3 modules enabling and idling through the intended clockctrl registers.
