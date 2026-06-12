# Research: sources/linux/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu381-hevc.c

## Purpose

This file implements the VDPU381 HEVC stateless backend. It converts V4L2 HEVC SPS/PPS/decode controls, scaling matrices, tile layout, RPS information, and DPB references into the private table and register format required by the hardware.

## Important APIs/Data Structures

- `struct rkvdec_hevc_sps`, `struct rkvdec_hevc_pps`, and `struct rkvdec_sps_pps_packet` model the hardware parameter packet.
- `struct rkvdec_hevc_priv_tbl` stores 64 parameter-set packets, RPS data, scaling factors, and HEVC CABAC data.
- `struct rkvdec_hevc_ctx` caches scaling/RPS controls and owns `struct rkvdec_vdpu381_regs_hevc`.
- `rkvdec_vdpu381_hevc_fmt_ops` exports the codec operations.

## Control Flow

`start()` validates the current SPS for supported chroma, bit depth, and negotiated dimensions, then allocates a coherent private table and copies the HEVC CABAC table. `run()` performs the shared HEVC preamble, assembles scaling lists and PPS/tile data, optionally assembles RPS when extended SPS RPS controls have been seen, fills reference/stride/base-address registers, schedules the watchdog, and enables decoding through the VDPU381 decode-enable register.

## Dependencies

The backend uses V4L2 stateless HEVC controls, shared HEVC helpers for tiles/scaling/RPS/reference lookup, RCB accessors, CABAC tables, DMA-contiguous vb2 buffers, and VDPU381 register layout definitions.

## Integration Points

`rkvdec.c` binds this backend to `V4L2_PIX_FMT_HEVC_SLICE` for VDPU381 variants. The HEVC extended SPS ST/LT RPS controls update flags in `struct rkvdec_ctx`, which this file checks before programming RPS. Interrupt completion, runtime PM, and request completion remain in the common core.

## Risks

Missing long-term or short-term SPS RPS controls only produces a rate-limited warning on VDPU381; the decode still runs and can output corrupted frames. Tile width/height packing is hand-coded and sensitive to off-by-one semantics. The backend assumes only 4:2:0 with matching luma/chroma bit depth, so future profile expansion needs careful validation changes.

## Test/Build Signals

Build signals include successful linkage of `rkvdec_vdpu381_hevc_fmt_ops` and HEVC common helper calls. Runtime signals include RK3588 HEVC frame-based decoding, correct rejection of unsupported SPS controls, no RPS warning for complete userspace requests, and normal ready interrupts before watchdog expiry.
