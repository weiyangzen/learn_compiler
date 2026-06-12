# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_hw.h

## Purpose
`mtk_vcodec_dec_hw.h` declares decoder child-hardware register constants, register-base indices, and the child hardware device structure.

## Important APIs/Data Structures
- `VDEC_HW_ACTIVE_ADDR`, `VDEC_HW_ACTIVE_MASK`, `VDEC_IRQ_CFG`, `VDEC_IRQ_CLR`, and `VDEC_IRQ_CFG_REG` describe interrupt/active-status registers.
- `IS_SUPPORT_VDEC_HW_IRQ(hw_idx)` suppresses IRQ support for `MTK_VDEC_LAT_SOC`.
- `enum mtk_vdec_hw_reg_idx` indexes child `SYS` and `MISC` register bases.
- `struct mtk_vdec_hw_dev` stores child platform device, parent decoder device, mapped registers, current context, IRQ, PM state, and hardware index.

## Control Flow
Child hardware probe fills `mtk_vdec_hw_dev`. IRQ handlers check active status and wake the current context using this structure. PM helpers retrieve child PM state through `mtk_vcodec_get_hw_dev()`.

## Dependencies
It depends on Linux I/O/platform headers and the main decoder driver header.

## Integration Points
This header ties the child hardware driver to common current-context utilities and decoder PM code.

## Risks
Register constants are hardware-specific; incorrect values can leave interrupts uncleared or active checks inverted. The IRQ-support macro is part of the hardware topology contract.

## Test/Build Signals
Build validates references from hardware and PM files. Runtime signals are correct child IRQ acknowledgement and PM enable/disable per hardware index.
