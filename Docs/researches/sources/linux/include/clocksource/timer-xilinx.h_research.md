# Research: sources/linux/include/clocksource/timer-xilinx.h

## Purpose
Defines register offsets, control bits, and helper prototypes for Xilinx timer/counter devices.

## Important APIs/Data Structures
Important macros/constants include `XILINX_TIMER_H`, `TCSR0`, `TLR0`, `TCR0`, `TCSR1`, `TLR1`, `TCR1`, `TCSR_MDT`, `TCSR_UDT`, `TCSR_GENT`, `TCSR_CAPT`, `TCSR_ARHT`, `TCSR_LOAD`, `TCSR_ENIT`. Important data structures/types include `clk`, `device_node`, `regmap`, `xilinx_timer_priv`. Important callable APIs include `xilinx_timer_tlr_cycles`, `xilinx_timer_get_period`.

## Control Flow
Driver code programs TCSR/TLR/TCR pairs, uses control bits to load, enable, auto-reload, interrupt, cascade, and choose direction, then calls helper functions to convert cycles and periods.

## Dependencies
Direct includes are `linux/compiler.h`.

## Integration Points
Used by Xilinx timer clocksource/clockevent and PWM-style consumers sharing the timer private data structure.

## Risks
Period/cycle conversion depends on the timer width and clock rate. Incorrect cascade or auto-reload bits can produce missed interrupts or inverted counting.

## Test/Build Signals
Xilinx platform builds, DT-probed timer registration, period calculations, and interrupt delivery validate the header contract.
