# Research: sources/linux/include/video/mach64.h

## Purpose
`mach64.h` is a register and bitfield catalog for ATI Mach64 framebuffer hardware. It names MMIO register offsets, PLL indices, CRTC/display bits, GUI engine controls, chip IDs, memory/DAC types, overlay/capture registers, LCD panel registers, and acceleration constants.

## Important APIs/Data Structures
There are no functions or structs in this header; its API is the macro namespace. Major groups include non-GUI MMIO registers for CRTC, DSP, cursor, clock, configuration, bus, DAC, memory, and LCD access; GUI registers for destination/source trajectory, host data, pattern, scissors, datapath, color compare, FIFO, engine status, overlay, capture, AGP, and setup engine; CRTC interrupt and display-control bits; DAC/mix/DSP/PLL fields; chip and PCI IDs with `IS_XL()` and `IS_MOBILITY()` helpers; memory type constants; acceleration limits and drawing constants; and LCD/power-management register indices and bitfields.

## Control Flow
Driver code uses the constants to probe chip identity from `CNFG_CHIP_ID`/configuration registers, set up PLL and display timings, configure CRTC pitch/offset/pixel width, initialize memory/DSP thresholds, enable DAC/display/cursor, and program the 2D engine for fills, blits, text, and color compare. Acceleration paths write datapath, source/destination, mix, and command registers, then poll `GUI_STAT` or FIFO state.

## Dependencies
The header is self-contained macro text and has no includes. Consumers must provide MMIO accessors and any integer types needed by their implementation.

## Integration Points
It integrates with Mach64 fbdev code, PCI chip probing, CRTC mode-setting, hardware cursor support, 2D acceleration, overlay/capture programming, LCD panel handling for LT/LT Pro variants, and power-management paths.

## Risks
The file contains many alias offsets and variant-specific definitions; using a register or bit for the wrong chip family can misprogram hardware. Some constants intentionally duplicate names/offsets for different engines, and one line in the source text reads `#define MACH64_CT 3Restore`, which is suspicious and would be a compile hazard if present in active preprocessor input. Interrupt acknowledge bits are write-sensitive, so confusing enable/status/ack masks can lose interrupts.

## Test/Build Signals
Build signals are successful compilation of Mach64 driver code using the macro set, especially around the chip-type defines. Runtime signals include chip detection, stable mode set, correct PLL/pixel clock, functioning cursor and acceleration, no FIFO errors, and correct suspend/resume or LCD behavior on mobile variants.
