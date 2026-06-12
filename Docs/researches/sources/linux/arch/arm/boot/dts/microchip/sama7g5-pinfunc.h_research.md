# Research: sources/linux/arch/arm/boot/dts/microchip/sama7g5-pinfunc.h

## Purpose
Defines the SAMA7G5 symbolic pin-function map used by DTS pinctrl nodes.

## Important APIs/Data Structures
The main data format is again `PINMUX_PIN(no, func, ioset)`, followed by a comprehensive set of per-pin macro constants describing GPIO mode and alternate functions such as FLEXCOM, CAN, ISC, audio, timers, and Ethernet signals.

## Control Flow
No executable control flow exists here; the header is a compile-time constant database consumed by DTS files and interpreted later by the SAMA7G5 pinctrl driver.

## Dependencies
Depends on the Device Tree binding convention shared by Microchip pinctrl drivers and on DTS sources including the right SoC-specific header for symbolic pin selection.

## Integration Points
This file is the compile-time glue between SAMA7G5 board DTS descriptions and runtime pinctrl configuration. It lets board authors write readable pin groups while preserving the exact packed encoding expected by the kernel.

## Risks
As with the other pin headers, the main danger is silent semantic mismatch between macros and silicon/driver expectations. The breadth of alternate functions also makes accidental copy/paste or generation errors plausible.

## Test/Build Signals
The immediate signal is successful DT compilation with resolved pin macros. Functional board peripherals are the real runtime test that the encodings match the hardware mux design.
