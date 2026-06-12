# Research: sources/linux/drivers/gpu/drm/mxsfb/lcdif_regs.h

## Purpose

This header defines the LCDIFv3 register map and bitfield helpers used by the i.MX LCDIF DRM driver. It is the hardware contract for `lcdif_drv.c` and `lcdif_kms.c`.

## Important APIs/Data Structures

- Register offsets cover `LCDC_V8_CTRL`, display timing registers, interrupt status/enable registers, control descriptor registers, CSC registers, and panic threshold registers.
- Bit definitions cover control reset/inversion, display line patterns, size/timing fields, D0/D1 interrupt bits, descriptor enable/shadow load, pixel format encodings, YUV swizzles, CSC modes, CSC coefficients, and panic thresholds.
- `REG_SET` and `REG_CLR` define the hardware's write-one set/clear register aliases.
- `LCDIF_MIN_*` and `LCDIF_MAX_*` provide DRM mode bounds.

## Control Flow

The header has no executable control flow. Its macros are used when the KMS code resets the block, selects bus and framebuffer formats, programs timings, updates DMA descriptors, controls shadow load, toggles interrupts, configures CSC, and sets FIFO panic thresholds.

## Dependencies

The macros assume Linux bit operations such as `BIT()` and `GENMASK()` are available through includers. They are paired with `FIELD_PREP()` in implementation code for masked fields such as panic thresholds.

## Integration Points

This file bridges DRM concepts to LCDIFv3 hardware values: DRM formats map to `CTRLDESCL0_5_BPP_*`, media bus formats map to `DISP_PARA_LINE_PATTERN_*`, DRM mode timings map to `DISP_SIZE`, `HSYN_PARA`, `VSYN_PARA`, and `VSYN_HSYN_WIDTH`, and DRM vblank support maps to `INT_STATUS_D0_VS_BLANK`.

## Risks

Register bit mistakes are high-impact because they directly change MMIO programming. Some fields are marked undocumented or inferred from downstream kernels, notably descriptor burst fields, so future hardware revisions may behave differently. The duplicated names from older MXSFB-style registers in the same header can be confusing; implementation code must use the `LCDC_V8_*` offsets for LCDIFv3.

## Test/Build Signals

Build validation comes from compiling all LCDIF users against these macros. Runtime signals are correct mode timing, stable page flips, working vblank IRQ enable/disable, correct RGB/YUV colors, and no FIFO panic or underrun symptoms under memory pressure.
