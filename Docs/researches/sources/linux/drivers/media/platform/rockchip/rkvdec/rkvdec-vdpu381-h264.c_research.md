# Research: sources/linux/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu381-h264.c

## Purpose

This file is the H.264 stateless decode backend for Rockchip VDPU381 hardware. It translates V4L2 H.264 SPS/PPS/decode controls and reference buffers into VDPU381 private tables, RPS data, scaling lists, CABAC tables, and MMIO register windows.

## Important APIs/Data Structures

- `struct rkvdec_sps`, `struct rkvdec_pps`, and `struct rkvdec_sps_pps` define the hardware parameter-set packet.
- `struct rkvdec_h264_priv_tbl` contains CABAC, scaling list, parameter sets, and RPS data in DMA memory.
- `struct rkvdec_h264_ctx` stores the private table, reference lists, and `struct rkvdec_vdpu381_regs_h264`.
- `rkvdec_vdpu381_h264_fmt_ops` exports the backend through `adjust_fmt`, `get_image_fmt`, `start`, `stop`, `run`, and `try_ctrl`.

## Control Flow

`start()` validates the active SPS, allocates the backend context and coherent private table, and copies the static H.264 CABAC table. `run()` applies the request controls, builds V4L2 P/B reference lists, assembles scaling/PPS/RPS tables, resolves DPB buffers, fills common and H.264 registers, completes request control setup, schedules the watchdog, and starts hardware with `VDPU381_REG_DEC_E`. `stop()` releases the coherent table and context.

## Dependencies

The backend depends on V4L2 H.264 control helpers, shared H.264 common helpers, `rkvdec-cabac.h`, `rkvdec-rcb.h`, DMA-contiguous vb2 buffers, and the VDPU381 register definitions.

## Integration Points

The core RKVDEC format table selects these ops for VDPU381 H.264. The backend consumes `ctx->decoded_fmt`, `ctx->colmv_offset`, RCB buffers allocated at stream-on, and V4L2 mem2mem source/destination buffers. Completion is handled by the common VDPU381 IRQ path in `rkvdec.c`.

## Risks

The hardware PPS table is indexed by userspace PPS id, so bad control validation could address the wrong parameter slot. Reference fallback to the current destination buffer avoids null registers but can mask invalid DPB entries. Stride and COLMV offsets must match capture buffer sizing from the core, or references and motion vectors overlap image data.

## Test/Build Signals

Build requires this file to match `rkvdec_vdpu381_h264_fmt_ops` declarations in `rkvdec.h`. Runtime signals include successful RK3588 H.264 stateless decode, valid 8-bit/10-bit and 4:2:0/4:2:2 image format negotiation, no watchdog timeout, and correct completion through `VDPU381_STA_INT_DEC_RDY_STA`.
