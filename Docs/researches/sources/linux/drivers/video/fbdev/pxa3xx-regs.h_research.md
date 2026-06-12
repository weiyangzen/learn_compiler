# Research: sources/linux/drivers/video/fbdev/pxa3xx-regs.h

## Purpose
`pxa3xx-regs.h` defines LCD controller register offsets and bitfield helpers for PXA LCD hardware used by `pxafb.c`. It covers base controller registers, DMA descriptors, overlay registers, command/smart-panel registers, control/status bits, timing field constructors, pixel-format encoding, and overlay-position macros.

## Important APIs/Data Structures
- No C structs or functions are defined; the file is macro-only behind `__ASM_ARCH_REGS_LCD_H`.
- Register offsets include `LCCR0..LCCR5`, `LCSR/LCSR1`, `LIIDR`, `FBR0..FBR6`, `FDADR0..FDADR6`, overlay controls `OVL1C*`/`OVL2C*`, `CMDCR`, and `PRSR`.
- Control bits include `LCCR0_ENB`, panel type/color/dual-scan/disable/mask bits, `LCCR3_*` pixel clock/polarity/format bits, `LCCR4_PAL_FOR_*`, `LCCR5_*` masks, and `LCSR*` status bits.
- Timing helpers such as `LCCR1_DisWdth()`, `LCCR1_HorSnchWdth()`, `LCCR2_DisHght()`, and `LCCR3_PixClkDiv()` pack fb timings into register fields.
- Overlay helpers include `OVLxC1_PPL()`, `OVLxC1_LPO()`, `OVLxC1_BPP()`, `OVLxC1_OEN`, `OVLxC2_XPOS()`, `OVLxC2_YPOS()`, and `OVL2C2_PFOR()`.
- Smart-panel helpers include `PRSR_DATA()`, `PRSR_ST_OK`, and `PRSR_CON_NT`.

## Control Flow
- This header has no direct control flow.
- `pxafb.c` uses these macros during mode activation, DMA descriptor setup, overlay enable/disable, IRQ acknowledgement, smart-panel command flushing, controller enable/disable, and option validation.

## Dependencies
- Self-contained preprocessor definitions.
- Semantically depends on the PXA LCD controller register layout.

## Integration Points
- Included by `pxafb.c`.
- The macros bridge `struct fb_var_screeninfo` values and platform `pxafb_mach_info` fields into hardware register writes.
- Overlay and smart-panel conditional code in `pxafb.c` depends heavily on this header.

## Risks
- Field constructors generally assume caller-provided values are already range checked; overflow can corrupt adjacent fields.
- Some register comments for `FBR3/FBR4/FBR5/FBR6` repeat “DMA Channel 2” and should not be treated as authoritative channel mapping without the macro names.
- Macros such as `LCCR1_DisWdth(Pixel)` subtract one, so zero inputs underflow; caller validation is required.
- `LCSR1_SOF(x)` uses `(x) - 1`, making channel numbering assumptions important.

## Test/Build Signals
- Compile tests should validate all macros used by `pxafb.c` are available under relevant config combinations.
- Static validation should focus on timing bounds before helper macros are called.
- Runtime signals are indirect: correct LCD timing, overlay placement, palette format, interrupt masking/acknowledgement, and smart-panel command status.
