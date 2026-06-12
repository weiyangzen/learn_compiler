# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_h264_if.c

## Purpose
This file implements the older MediaTek stateful H.264 VPU decoder interface. It parses start codes enough to identify NAL type, passes bitstream and output buffer DMA addresses to firmware, manages prediction and motion-vector working buffers, and exposes display/free frame buffers reported by firmware.

## Important APIs and Data Structures
- Exported interface: `vdec_h264_if`.
- Entry points: `vdec_h264_init()`, `vdec_h264_decode()`, `vdec_h264_get_param()`, and `vdec_h264_deinit()`.
- `struct vdec_h264_inst` holds the context, VPU instance, prediction buffer, MV buffers, and firmware VSI pointer.
- `struct vdec_h264_vsi` is the AP/VPU shared state containing header buffer, working buffer DMAs, free/display ring lists, decode info, picture info, and crop rectangle.
- `struct h264_ring_fb_list` and `struct h264_fb` describe firmware-managed buffer queues and frame-buffer addresses.

## Control Flow
Initialization allocates an instance, initializes firmware with `IPI_VDEC_H264`, maps the VPU VSI, and allocates a prediction buffer. Decode treats `bs == NULL` as a VPU reset. For normal input it finds a 3- or 4-byte start code, records the NAL header byte and type, copies PPS header data into `hdr_buf` for firmware-side parsing when needed, writes bitstream and frame-buffer addresses into `vsi->dec`, and starts firmware with the bitstream size and NAL byte.

If firmware reports a resolution change, the driver reads picture info and reallocates MV buffers when requested. Slice NALs wait for hardware completion, then call `vpu_dec_end()`. Errors return the supplied output frame to the free ring. `get_param` drains firmware-populated display/free rings and returns picture, crop, or DPB size metadata.

## Dependencies
The implementation depends on MediaTek VPU decode calls, `mtk_vcodec_wait_for_done_ctx()`, `mtk_vcodec_mem_alloc/free()`, MediaTek decoder platform context, and hardware/VPU-defined VSI layout. It uses no V4L2 stateless controls; firmware parses most H.264 syntax.

## Integration Points
The decoder framework calls `vdec_h264_if` for legacy H.264 streams. Capture and output queue ownership is coordinated through `struct vdec_fb` pointers passed into `decode()` and later returned through `GET_PARAM_DISP_FRAME_BUFFER` and `GET_PARAM_FREE_FRAME_BUFFER`. Format negotiation consumes `GET_PARAM_PIC_INFO`, `GET_PARAM_DPB_SIZE`, and `GET_PARAM_CROP_INFO`.

## Risks
Ring-list validity depends on firmware not writing out-of-range indices or counts; `check_list_validity()` prevents obvious corruption but drops buffers if invalid. `find_start_code()` only checks the beginning of the buffer. PPS copy into `hdr_buf` rejects headers larger than 1024 bytes. MV buffer allocation loops can leak already allocated buffers on mid-loop failure until deinit/free paths run. Error paths put the current frame into the free list, so callers must not also recycle it.

## Test/Build Signals
Build signals are successful compilation with MediaTek VPU and decoder headers. Runtime signals include VPU init success, valid NAL start-code detection, correct resolution-change notification, MV buffer allocation at resolution boundaries, no ring-list validity errors, and proper display/free buffer return. Tests should include SPS/PPS handling, IDR and non-IDR slice decode, invalid start codes, resolution change, flush/reset, and capture-buffer recycle behavior.
