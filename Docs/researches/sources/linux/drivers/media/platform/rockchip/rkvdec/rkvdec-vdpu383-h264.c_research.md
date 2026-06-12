# Research: sources/linux/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu383-h264.c

## Purpose

This file is the H.264 stateless backend for VDPU383 hardware. It performs the same high-level job as the VDPU381 H.264 backend but targets the VDPU383 global-table layout, RCB address/size descriptors, and separate link-register decode start sequence.

## Important APIs/Data Structures

- `struct rkvdec_sps`, `struct rkvdec_pps`, and `struct rkvdec_sps_pps` define the VDPU383 H.264 global parameter table entry.
- `struct rkvdec_h264_priv_tbl` stores CABAC, scaling list, parameter set, and RPS data.
- `struct rkvdec_h264_ctx` owns the private table, reference lists, and `struct vdpu383_regs_h26x`.
- Helper functions `set_field_order_cnt()` and `set_dec_params()` pack DPB POC and reference flags into the PPS payload.
- `rkvdec_vdpu383_h264_fmt_ops` exports the backend to the core.

## Control Flow

`start()` validates SPS and allocates the coherent private table. `run()` applies request controls, builds reference lists, writes scaling/PPS/RPS tables, resolves reference buffers, configures VDPU383 common/codec registers, completes the request, schedules the watchdog, writes the timeout to the link block, clears `VDPU383_LINK_IP_ENABLE`, and starts decode through `VDPU383_LINK_DEC_ENABLE`.

## Dependencies

The backend depends on V4L2 H.264 helpers, shared RKVDEC H.264 helpers, CABAC data, RCB accessors, vb2 DMA-contig addresses, and `rkvdec-vdpu383-regs.h`.

## Integration Points

`rkvdec.c` selects this backend for the `rockchip,rk3576-vdec` variant. It relies on core-managed RCB allocation, COLMV offset sizing, runtime PM, watchdog, and VDPU383 interrupt completion. VDPU383 common address registers receive both RCB offset and size, unlike VDPU381.

## Risks

The SPS fields `pic_width_in_mbs` and `pic_height_in_mbs` are populated with pixel dimensions for this hardware packet, so their names are misleading. Field-picture height adjustment must match V4L2 decode flags. The file includes `<linux/iopoll.h>` but does not use polling here, which may indicate leftover or future reset sequencing.

## Test/Build Signals

Build signals include the exported ops symbol and register structure compatibility. Runtime signals include RK3576 H.264 decode, correct field-picture output, valid RCB size programming, ready interrupts from the link block, and no watchdog timeout after `VDPU383_LINK_DEC_ENABLE`.
