# Research: sources/linux/drivers/gpu/drm/mxsfb/mxsfb_regs.h

## Purpose

This header defines the register offsets and bitfields for older MXSFB/eLCDIF display controllers. It is the hardware programming vocabulary used by `mxsfb_drv.c` and `mxsfb_kms.c`.

## Important APIs/Data Structures

- Register offsets cover `LCDC_CTRL`, `LCDC_CTRL1`, V3/V4 transfer and buffer registers, timing registers, CRC status, debug, and overlay AS registers.
- Bit macros cover reset/clock gate/run control, bus width, word length, byte packaging, frame-done IRQs, outstanding AXI requests, timing fields, debug sync bits, and overlay format/alpha/color-key controls.
- `REG_SET` and `REG_CLR` define hardware set/clear aliases.
- `MXSFB_MIN_*` and `MXSFB_MAX_*` define DRM mode bounds.

## Control Flow

The header has no executable flow. KMS code uses these macros to reset the block, configure bus and pixel format, program mode timing, update framebuffer and overlay DMA addresses, enable interrupts, clear status, and configure overlay blending.

## Dependencies

The macros require kernel bit helpers such as `BIT()`. The actual register layout is selected in code through `struct mxsfb_devdata`, because V3 and V4/V6 hardware use different offsets for transfer count and buffer registers.

## Integration Points

The file maps DRM abstractions to hardware fields: DRM framebuffer formats become `CTRL_WORD_LENGTH_*` and `AS_CTRL_FORMAT_*`; display timings become `TRANSFER_COUNT_*` and `VDCTRL*`; vblank becomes `CTRL1_CUR_FRAME_DONE_IRQ`; overlay planes become `LCDC_AS_*` writes.

## Risks

Incorrect offsets or masks can program the wrong hardware block, especially across V3/V4/V6 variants. Some features are only valid when the matched `mxsfb_devdata` says they exist, such as overlay, CTRL2, and CRC status. The set/clear alias scheme makes accidental plain writes to alias offsets particularly dangerous.

## Test/Build Signals

Build validation comes from compiling all MXSFB users. Runtime signals include correct resolution/timing, frame-done IRQs, stable reset/enable sequencing, optional overlay behavior on supported hardware, and absence of FIFO underflow or shifted-frame symptoms.
