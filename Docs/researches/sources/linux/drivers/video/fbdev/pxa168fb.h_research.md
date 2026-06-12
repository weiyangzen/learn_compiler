# Research: sources/linux/drivers/video/fbdev/pxa168fb.h

## Purpose
`pxa168fb.h` is the local hardware register and bitfield definition header for the Marvell PXA168/PXA910 LCD controller driver. It provides offsets, masks, bit constructors, pixel-format encodings, DMA control bit positions, dumb-panel modes, and I/O pad modes used by `pxa168fb.c`.

## Important APIs/Data Structures
- No C structs or functions are defined; the file is macro-only behind `__PXA168FB_H__`.
- Register offset groups include DMA start/pitch/size registers, graphics and video overlays, cursor, screen totals/porches, color key, SPI/smart panel paths, SRAM/palette/gamma, clock divider, contrast/saturation/hue, dumb panel control, I/O pad control, and IRQ enable/status.
- Constructor macros such as `CFG_DMA_OVSA_*`, `CFG_GRA_*`, `CFG_*_MASK`, `SCLK_SOURCE_SELECT()`, `CLK_INT_DIV()`, and `GRA_FRAME_IRQ0_ENA()` encode field values for register writes.
- Pixel mode constants include `VMODE_*` and `GMODE_*` variants for RGB, YUV, smart-panel command, palette, and reserved formats.
- Dumb-panel constants include `DUMB16_RGB565_*`, `DUMB18_RGB666_*`, `DUMB12_RGB444_*`, `DUMB24_RGB888_*`, and `DUMB_BLANK`.
- I/O pad constants include dumb and smart panel bus variants such as `IOPAD_DUMB24`, `IOPAD_DUMB16GPIO`, and `IOPAD_SMART8BOTH`.

## Control Flow
- This header has no runtime control flow.
- Runtime flow appears when `pxa168fb.c` composes these macros into register values during mode setting, blanking, palette programming, clock setup, IRQ enable/ack, and panel-output configuration.

## Dependencies
- It is self-contained apart from standard preprocessor support.
- It is included by `pxa168fb.c` and depends semantically on the LCD controller register layout.

## Integration Points
- `pxa168fb.c` uses this header to program `LCD_CFG_SCLK_DIV`, `LCD_SPU_DMA_CTRL0/1`, `LCD_CFG_GRA_*`, `LCD_SPU_DUMB_CTRL`, `SPU_IOPAD_CONTROL`, `SPU_IRQ_ENA`, and `SPU_IRQ_ISR`.
- Platform data fields such as dumb mode and I/O pad allocation are expected to match these constants.

## Risks
- Macro-only register headers can silently accept out-of-range values because most field constructors do not mask inputs.
- Several field names overlap enable/status terminology; driver code must use the correct macro for IRQ enable versus ISR status.
- Bit constants with leading zero numeric spellings, such as `DMA1_ALPHA 08`, are suspicious in C preprocessing and should be validated by the build.
- Incorrect platform data values can create invalid register writes because there are no typed enums or validation helpers in this header.

## Test/Build Signals
- Build validation is primarily compiler/preprocessor success when included by `pxa168fb.c`.
- Useful static checks include ensuring every macro used by `pxa168fb.c` is defined and that integer constants parse as intended.
- Runtime validation comes indirectly from successful LCD register programming: correct clock divider, panel mode, DMA enable, palette writes, and IRQ acknowledgement.
