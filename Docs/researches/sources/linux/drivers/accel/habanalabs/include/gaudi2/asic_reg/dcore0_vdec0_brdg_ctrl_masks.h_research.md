# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_masks.h

## Purpose
Defines bitfield encodings for the VDEC0 bridge-control register block. The header gives names to interrupt-cause bits, idle and graceful-stop flags, AXI protocol controls, watchdog settings, and violation-capture fields.

## Important APIs/Data Structures
The effective API is the `*_SHIFT` and `*_MASK` pairs. Important families include `DCORE0_VDEC0_BRDG_CTRL_CAUSE_INTR_*`, `*_GIC_INTR_MASK`, `*_DEC_*PROT`, `*_DEC_AXI_LEGAL_AXSIZE`, graceful-stop bits, and the sticky violation/address capture fields. The file exports 334 field macros total; representative entries are `DCORE0_VDEC0_BRDG_CTRL_CGM_DISABLE_VAL_SHIFT`, `DCORE0_VDEC0_BRDG_CTRL_CGM_DISABLE_VAL_MASK`, `DCORE0_VDEC0_BRDG_CTRL_IDLE_MASK_VAL_SHIFT`, `DCORE0_VDEC0_BRDG_CTRL_IDLE_MASK_VAL_MASK`, `DCORE0_VDEC0_BRDG_CTRL_APB_CGM_CNT_VAL_SHIFT`, `DCORE0_VDEC0_BRDG_CTRL_APB_CGM_CNT_VAL_MASK`.

## Control Flow
Users pair this file with `dcore0_vdec0_brdg_ctrl_regs.h`: shift values into the appropriate field for configuration writes, then mask fault or interrupt snapshots during bridge diagnostics.

## Dependencies
Depends only on the preprocessor and on consumers that also use the matching address header. The file publishes 167 shift macros and 167 mask macros, so it is the semantic companion to the raw bridge MMIO map.

## Integration Points
Integrates with VDEC bridge bring-up, interrupt routing, and protocol hardening. Any bridge-control code that writes or decodes packed fields should use this header.

## Risks
The primary risk is semantic drift between field macros and register addresses. There is also the usual danger of writing unmasked values into multi-field control words or misreading sticky violation snapshots.

## Test/Build Signals
Build-time signal is modest because the file is macro-only. Stronger validation comes from runtime interrupt and fault behavior after representative fields are exercised.
