# Research: sources/linux/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu383-regs.h

## Purpose

This header defines the VDPU383 register layout for RK3576-class H.264/HEVC decode. It covers both the function MMIO block written with codec state and the link MMIO block used for timeout, IP enable, interrupt, and decode-start control.

## Important APIs/Data Structures

- `VDPU383_OFFSET_*` macros identify common, codec-parameter, common-address, and codec-address register groups.
- `VDPU383_LINK_*`, `VDPU383_DEC_E_BIT`, `VDPU383_IP_CRU_MODE`, and interrupt bit macros drive the link block.
- `struct vdpu383_regs_common` models mode, important enable, block gating, timeout, IRQ status, error control, and QoS fields.
- `struct vdpu383_regs_common_addr` stores stream, RPS, CABAC, global, scan-list, and RCB offset/size pairs.
- `struct vdpu383_regs_h26x_addr`, `struct vdpu383_regs_h26x_params`, and `struct vdpu383_regs_h26x` model the H.264/HEVC register payload used by both codec backends.

## Control Flow

Codec backends fill `struct vdpu383_regs_h26x` and write its groups into the function register space. Decode is then started separately by writing timeout and IP/decode-enable values into `rkvdec->link`. The common IRQ handler reads and clears `VDPU383_LINK_STA_INT`, disables link interrupts, and completes the mem2mem job.

## Dependencies

The header depends on Linux type and bit macros. It is consumed by both VDPU383 codec backends and by `rkvdec.c` for interrupt control.

## Integration Points

The `rkvdec_dev` object must expose both `regs` and `link` mappings for variants with `has_single_reg_region == false`. RCB allocation integrates through `reg140_162_rcb_info`, where each entry carries both offset and size.

## Risks

The include guard spells `VDPU838`, which is harmless if unique but confusing. Register arrays must stay aligned with variant RCB table lengths and codec reference counts. Link interrupt clearing uses write-mask style helpers in `rkvdec.c`, so bit definitions must match the hardware write-one/write-mask behavior.

## Test/Build Signals

Build coverage comes from VDPU383 H.264/HEVC and the common IRQ path. Runtime signals include successful function/link resource mapping, decode starts via `VDPU383_LINK_DEC_ENABLE`, clean interrupt clearing/disabling, and correct RCB offset/size programming.
