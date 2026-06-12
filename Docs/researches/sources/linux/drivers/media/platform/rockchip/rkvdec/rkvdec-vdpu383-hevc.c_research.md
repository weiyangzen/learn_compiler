# Research: sources/linux/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu383-hevc.c

## Purpose

This file implements HEVC stateless decode support for VDPU383 hardware. It packs SPS, PPS, PPS extensions, POC, reference-valid, tile, RPS, scaling-list, and CABAC state into the VDPU383 private table and programs the H.26x register window.

## Important APIs/Data Structures

- `struct rkvdec_hevc_sps_pps` is a single packed global table record containing SPS, PPS, extension, POC, and tile information.
- `struct rkvdec_hevc_priv_tbl` contains the single parameter record plus RPS, scaling factors, and CABAC table.
- `struct rkvdec_hevc_ctx` holds the coherent table, cached scaling/RPS controls, and `struct vdpu383_regs_h26x`.
- `set_column_row()` and `set_pps_ref_pic_poc()` pack tile and DPB POC arrays.
- `rkvdec_vdpu383_hevc_fmt_ops` exports the backend.

## Control Flow

`start()` validates the current SPS and allocates the private table. `run()` applies request controls, refuses decode when required extended SPS long/short-term RPS controls are missing, assembles scaling, parameter, and RPS tables, fills stream/output/reference/COLMV/RCB registers, completes request setup, schedules the watchdog, writes the link timeout, enables `VDPU383_IP_CRU_MODE`, and starts decode.

## Dependencies

The file depends on V4L2 HEVC stateless controls, shared HEVC helper functions, CABAC data, RCB accessors, DMA-contiguous vb2 buffers, and the VDPU383 register header.

## Integration Points

The core format table binds this backend to VDPU383 HEVC. The backend consumes `ctx->has_sps_lt_rps` and `ctx->has_sps_st_rps`, set by the generic control callback in `rkvdec.c`. Completion is handled by the VDPU383 IRQ handler, which clears and disables link interrupts.

## Risks

Unlike VDPU381, missing RPS controls return `-EINVAL` because VDPU383 can fault the IOMMU without them. The parameter structure uses dense bitfields for many HEVC extension values, so profile expansion is fragile. The reference loop programs `ARRAY_SIZE(dpb) - 1` entries, making the assumed hardware reference count important.

## Test/Build Signals

Build signals include successful linkage of `rkvdec_vdpu383_hevc_fmt_ops`. Runtime signals include RK3576 HEVC decode, clean rejection of incomplete RPS requests, no IOMMU page faults, valid 8-bit and 10-bit 4:2:0 output, and ready completion before watchdog expiry.
