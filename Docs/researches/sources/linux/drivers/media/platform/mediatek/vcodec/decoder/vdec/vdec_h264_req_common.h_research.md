# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_h264_req_common.h

## Purpose
This header defines the shared MediaTek H.264 stateless request ABI used by the single-core and multi-core H.264 decoder implementations. It declares constants, firmware-facing parameter structures, DPB/reference structures, and helper prototypes implemented in `vdec_h264_req_common.c`.

## Important APIs and Data Structures
- Constants: NAL type helpers, prediction-buffer size, macroblock unit size, per-macroblock MV storage size, and `H264_MAX_MV_NUM`.
- Firmware structs: `mtk_h264_sps_param`, `mtk_h264_pps_param`, `mtk_h264_slice_hd_param`, `slice_api_h264_scaling_matrix`, `slice_api_h264_decode_param`, and `mtk_h264_dpb_info`.
- DPB/reference structs: `slice_h264_dpb_entry` and `h264_fb`.
- Declared helpers cover control lookup, SPS/PPS/slice/scaling/decode copy, DPB update/fill, reflist conversion, MV buffer sizing, and start-code detection.

## Control Flow
The header itself has no runtime control flow, but it fixes the data contract that request decoder files follow. A caller obtains V4L2 controls, copies them into the firmware structs declared here, resolves DPB timestamps to DMA addresses, fills reference lists, and places the resulting block into a VSI before starting firmware.

## Dependencies
The header depends on Linux module/slab headers, V4L2 H.264 stateless control definitions, V4L2 mem2mem, vb2 DMA-contig, and `mtk_vcodec_dec_drv.h`. It is tightly coupled to the request decoder source files and the firmware ABI layout.

## Integration Points
Both `vdec_h264_req_if.c` and `vdec_h264_req_multi_if.c` include this header. It is the main shared contract between the V4L2 request API and MediaTek H.264 firmware, and it avoids duplicate struct definitions between single and LAT/core decoder paths.

## Risks
Any layout or type change can break firmware compatibility. The structs use compact integer fields, so V4L2 range or signedness changes must be reviewed carefully. `H264_MAX_MV_NUM` and DPB array dimensions are assumed by allocation and firmware-copy code. The header declares field-related members even though field decoding is not fully supported by the implementation.

## Test/Build Signals
Build failures in consumers are the primary signal for prototype or include drift. ABI-sensitive validation should compare `sizeof()` debug logs from decoder init with firmware expectations. Runtime tests for all H.264 request backends exercise this header indirectly through control translation, DPB reference resolution, and MV buffer allocation.
