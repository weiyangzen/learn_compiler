# Research: sources/linux/drivers/media/platform/nuvoton/npcm-regs.h

## Purpose
This header defines register offsets, masks, timing constants, and format geometry constants for the Nuvoton NPCM VCD/ECE video driver.

## Important APIs/data structures
The VCD block definitions cover frame-buffer addresses, line pitch, capture resolution, mode, command, status, interrupts, resolution-change timing, FIFO threshold, buffer size, and timeout. ECE definitions cover compression control/status, frame-buffer and encoded-data base addresses, rectangle coordinates/dimensions, line pitch encodings, HEXTILE control, rectangle offset, tile size, and timeout. GCR/GFXI definitions cover graphics interface reset/status, resolution counters, and pixel-clock PLL fields.

## Control flow
There is no executable flow. The C driver uses these constants to reset hardware, configure capture resolution and line pitch, detect resolution changes, build diff rectangles, and drive HEXTILE compression.

## Dependencies
The header expects standard kernel bitfield macros such as `BIT` and `GENMASK` to be visible through including C files. It is tied to NPCM VCD, ECE, GCR, and GFXI register layouts.

## Integration points
`npcm-video.c` consumes all register groups through regmap accessors. The constants bridge device-tree MMIO resources and the V4L2 capture/compression logic.

## Risks
The shared `VCD_FB_SIZE` limit of `0x500000` must remain sufficient for supported 1920x1200 RGB565 frame buffers. Line-pitch encodings are discrete, so pitch calculation must stay synchronized with ECE and VCD expectations. Incorrect bit masks can break resolution-change IRQ handling or compression offsets.

## Test/build signals
Compile signal is successful inclusion by `npcm-video.c`. Runtime signals include correct VCD status IRQs, stable resolution reads, valid line-pitch programming, and plausible HEXTILE rectangle offsets/sizes.
