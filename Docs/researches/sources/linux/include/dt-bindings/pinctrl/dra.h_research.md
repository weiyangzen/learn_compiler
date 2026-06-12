# Research: sources/linux/include/dt-bindings/pinctrl/dra.h

## Purpose
Defines DRA7 pinctrl mux modes, virtual modes, electrical flags, address-offset helper, and IODELAY helpers.

## Important APIs/Data Structures
The API includes mux modes 0-15, virtual modes with `MODE_SELECT`, pull/input/slew/wakeup flags, active `PIN_*` compositions, `DRA7XX_CORE_IOPAD(pa, val)`, and `A_DELAY_PS`/`G_DELAY_PS` delay field helpers.

## Control Flow
DTS pinctrl tables use these macros to emit pad offset/value cells and optional delay values. The DRA pinctrl/IODELAY drivers program padconf and delay registers.

## Dependencies
Self-contained; values reflect DRA7 padconf and IODELAY encoding.

## Integration Points
Integrated by DRA7 board DTS files for core pad muxing, wakeup-capable pins, and timing-sensitive interfaces.

## Risks
Virtual modes may glitch according to the header comment. Address helper macros emit adjacent cells, so malformed DTS use can be hard to diagnose. Delay helpers mask to 16 bits and do not validate timing feasibility.

## Test/Build Signals
Signals include dtc preprocessing, pinctrl and IODELAY state application, suspend/wakeup behavior, and reliable operation of high-speed or timing-sensitive peripherals.
