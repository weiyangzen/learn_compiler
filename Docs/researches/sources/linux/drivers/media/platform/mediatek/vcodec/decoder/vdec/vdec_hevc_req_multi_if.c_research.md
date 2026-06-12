# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_hevc_req_multi_if.c

## Purpose
This file implements the MediaTek stateless HEVC request decoder for LAT/core hardware. It converts V4L2 HEVC controls into firmware ABI structures, manages motion-vector and wrap buffers, runs LAT decode, passes transcoded data to core decode, and completes capture buffers.

## Important APIs and Data Structures
- Exported interface: `vdec_hevc_slice_multi_if`.
- Entry points: `vdec_hevc_slice_init()`, `vdec_hevc_slice_decode()`, `vdec_hevc_slice_get_param()`, and `vdec_hevc_slice_deinit()`.
- Control conversion structs: `mtk_hevc_sps_param`, `mtk_hevc_pps_param`, `mtk_hevc_slice_header_param`, `slice_api_hevc_scaling_matrix`, and `slice_api_hevc_decode_param`.
- Firmware structs: `vdec_hevc_slice_vsi`, `vdec_hevc_slice_info`, `vdec_hevc_slice_mem`, `vdec_hevc_slice_fb`, and `vdec_hevc_slice_share_info`.
- Instance state: `vdec_hevc_slice_inst` owns LAT/core VSI pointers, MV buffers, HEVC wrap buffer, VPU instance, and resolution flags.

## Control Flow
Initialization creates a LAT/core VPU session with codec and capture type, splits the firmware VSI into LAT and core regions, marks resolution and MV reallocation pending, and allocates the HEVC wrap buffer. LAT decode initializes the message queue, resets on flush after waiting for LAT buffers to drain, dequeues a LAT buffer, fetches V4L2 HEVC controls, copies SPS/PPS/scaling/decode summary data, copies source metadata into the LAT buffer, performs resolution-change MV allocation, sets LAT buffer addresses, starts firmware, optionally queues core early in inner-racing mode, waits for LAT IRQ, handles firmware buffer-full errors, updates the UBE write pointer, and queues core work.

Core decode receives the LAT buffer, copies syntax parameters into the core VSI, obtains a capture buffer, sets output and reference/transcoded buffer addresses including the HEVC wrap buffer, copies metadata to the next destination buffer, fills the decode DPB/reference DMA info from timestamps, runs `vpu_dec_core()`, waits for the core IRQ, ends core decode, updates the UBE read pointer, and calls `cap_to_disp()`.

## Dependencies
The file depends on V4L2 stateless HEVC controls and constants, vb2 DMA-contig, MediaTek VPU LAT/core APIs, `vdec_msg_queue`, mem2mem queue helpers, `mtk_vcodec_wait_for_done_ctx()`, and platform hooks for capture buffers and completion. Unlike H.264, the HEVC conversion helpers are local to this file.

## Integration Points
`vdec_hevc_slice_multi_if` is the decoder-framework interface for HEVC request decoding on multi-core-capable MediaTek hardware. It uses `ctx->ctrl_hdl` for request controls, `ctx->picinfo` for size and plane calculations, `ctx->msg_queue` for LAT/core handoff, and `ctx->dev->vdec_pdata` for capture-buffer handling.

## Risks
Pure single-core hardware is rejected by `decode()`, so selection must avoid this backend on unsupported devices. The PPS copy function repeats several fields and contains a misspelled `pps_disable_deflocking_filter` member, which is ABI-sensitive. DPB entries with missing buffers are logged but do not abort decode-parameter filling. Buffer-full errors depend on firmware numeric codes. Core chroma address calculation differs between one-plane and two-plane formats and must match `picinfo` sizes.

## Test/Build Signals
Build signals include successful compilation with stateless HEVC V4L2 controls and LAT/core APIs. Runtime signals include VPU init success, wrap buffer allocation, correct picinfo from firmware, MV buffer allocation at resolution changes, valid DPB DMA lookup, no LAT/core timeouts, CRC debug output, and UBE pointer advancement. Tests should cover I/P/B HEVC request frames, reference timestamps, one-plane and two-plane capture formats, resolution changes, flush, LAT trans-buffer-full errors, no capture-buffer conditions, and non-inner-racing versus inner-racing devices.
