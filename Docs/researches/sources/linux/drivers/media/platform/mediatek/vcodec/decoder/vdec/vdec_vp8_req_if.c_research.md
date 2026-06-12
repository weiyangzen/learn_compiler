# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_vp8_req_if.c

## Purpose
This file implements the stateless VP8 request decoder backend for MediaTek hardware. It consumes `V4L2_CID_STATELESS_VP8_FRAME`, resolves the last/golden/alt reference frames by timestamp, sets firmware-visible working buffers and output DMAs, and performs one decode transaction per frame.

## Important APIs and Data Structures
- Exported interface: `vdec_vp8_slice_if`.
- Entry points: `vdec_vp8_slice_init()`, `vdec_vp8_slice_decode()`, `vdec_vp8_slice_get_param()`, and `vdec_vp8_slice_deinit()`.
- `struct vdec_vp8_slice_inst` owns segmentation, wrap-Y, wrap-C, and VLD prediction buffers plus VPU/VSI state.
- `struct vdec_vp8_slice_vsi` contains decode status, picture info, and three reference DPB records.
- `vdec_vp8_slice_get_decode_parameters()` maps VP8 reference timestamps from the V4L2 frame control to capture-buffer DMA addresses.

## Control Flow
Initialization creates the instance, initializes firmware using the LAT/core IPI IDs and codec/capture type, maps the VSI, and allocates four fixed-size working buffers. Decode clears `*res_chg`, resets firmware on flush, obtains the current capture buffer internally, copies source metadata to destination metadata, writes bitstream and output frame DMA addresses into the VSI, fills reference DPB information from the stateless VP8 frame control, starts firmware, handles firmware-reported resolution change, waits for core interrupt with a 50 ms timeout, ends VPU decode, logs CRCs, and increments the decoded frame counter.

## Dependencies
The backend depends on V4L2 VP8 stateless controls, mem2mem and vb2 DMA-contig APIs, MediaTek VPU calls, `mtk_vcodec_wait_for_done_ctx()`, and platform capture-buffer acquisition. It uses `ctx->picinfo` and capture queue format to compute chroma addresses for single-plane output.

## Integration Points
The file plugs into the common decoder interface through `vdec_vp8_slice_if`. The request API provides frame-header timestamps for last/golden/alt references. Format negotiation calls `GET_PARAM_PIC_INFO`, `GET_PARAM_DPB_SIZE`, and optionally `GET_PARAM_CROP_INFO`, though crop is reported as unnecessary.

## Risks
The code does not return an acquired capture buffer on all error paths in this file. Reference timestamp lookup logs missing refs for inter frames but continues with `reference_flag = 0`. The frame-header type is derived from `frame_header->flags >> 1`, which relies on V4L2 flag layout matching firmware expectations. Resolution changes are "never initiated by us" at function start, but firmware can still set `dec.resolution_changed` and return early.

## Test/Build Signals
Build signals include availability of `V4L2_CID_STATELESS_VP8_FRAME` and MediaTek decoder queue APIs. Runtime signals include successful allocation of all four working buffers, valid reference DMA lookup for last/golden/alt frames, decode IRQ completion, CRC logs, and correct DPB size reporting. Tests should cover key frames with missing refs, inter frames with all references, single-plane and two-plane output formats, flush/reset, firmware-reported resolution change, missing capture buffers, and timeout/error handling.
