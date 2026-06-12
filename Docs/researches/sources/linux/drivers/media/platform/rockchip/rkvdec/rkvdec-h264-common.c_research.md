# Research: sources/linux/drivers/media/platform/rockchip/rkvdec/rkvdec-h264-common.c

## Purpose

This file holds H.264 helper logic shared by Rockchip decoder variants. It translates stateless V4L2 H.264 controls into hardware reference-picture structures, scaling-list blobs, decoded format choices, SPS validation, and a per-run control snapshot.

## Important APIs/Data Structures

- `lookup_ref_buf_idx()` maps active H.264 DPB entries from `reference_ts` to capture-queue `vb2_buffer` pointers.
- `assemble_hw_rps()` fills `struct rkvdec_rps` with frame numbers and packed reference-list entries for P, B0, and B1 lists.
- `assemble_hw_scaling_list()` copies V4L2 H.264 4x4 and 8x8 scaling matrices when the PPS indicates a scaling matrix is present.
- `rkvdec_h264_adjust_fmt()` forces one capture plane and supplies a default `sizeimage` using a 2-byte-per-pixel maximum depth.
- `rkvdec_h264_get_image_fmt()` maps SPS bit depth and chroma format to `RKVDEC_IMG_FMT_420/422_8/10BIT`.
- `rkvdec_h264_validate_sps()` rejects unsupported chroma formats, mismatched luma/chroma depth, unsupported bit depths, and SPS dimensions larger than the coded format.
- `rkvdec_h264_run_preamble()` gathers the active decode params, SPS, PPS, scaling matrix controls, and common source/destination buffers.

## Control Flow

The decode backend first calls `rkvdec_h264_run_preamble()` to populate `struct rkvdec_h264_run`. Reference buffers are then resolved with `lookup_ref_buf_idx()`. V4L2 reflist builder output is passed to `assemble_hw_rps()`, which zeros the hardware RPS, copies active frame numbers, then iterates over the P, B0, and B1 lists and packs reference indices plus validity and bottom-field flags through `set_dpb_info()`. Scaling-list assembly is independent and only copies matrix payloads when the PPS flag is set.

Validation flow is separate from decode runs: `rkvdec_h264_validate_sps()` is called from codec start and try-control handling. Format negotiation uses `rkvdec_h264_adjust_fmt()` and `rkvdec_h264_get_image_fmt()` through the backend ops table.

## Dependencies

- Uses V4L2 stateless H.264 controls and helpers from `<media/v4l2-h264.h>`.
- Uses mem2mem and videobuf2 queue APIs from `<media/v4l2-mem2mem.h>`.
- Depends on `rkvdec.h` for `struct rkvdec_ctx`, `struct rkvdec_run`, and image-format enums.
- Depends on `rkvdec-h264-common.h` for the hardware-facing RPS and scaling-list structs.

## Integration Points

- `rkvdec-h264.c` calls these helpers from its `.run`, `.adjust_fmt`, `.try_ctrl`, and `.get_image_fmt` operations.
- Capture queue lookup integrates userspace-supplied DPB timestamps with the driver-owned capture buffers.
- The generated RPS and scaling-list structures live inside the H.264 backend's DMA-coherent private table and are later referenced by hardware registers.
- `rkvdec_run_preamble()` and `rkvdec_run_postamble()` bracket codec-specific run preparation in the top-level rkvdec framework.

## Risks

- Missing DPB buffers are tolerated by storing `NULL`, but this means later code must consistently substitute the destination buffer and mark invalid references.
- `assemble_hw_rps()` iterates to `builder->num_valid` for every list; correctness depends on V4L2 reflist builder invariants and list array sizes.
- Inactive DPB entries leave `frame_num` at zero after `memset`; the comment warns that a valid-looking zero at the wrong place can corrupt output, so active/inactive handling is delicate.
- SPS validation must stay aligned with actual hardware capabilities. The H.264 helper allows 4:2:2, while HEVC validation in this group does not.

## Test/Build Signals

- Build signal: the common file must compile with the H.264 V4L2 control definitions and packed RPS bitfield layout from the header.
- Format negotiation signal: trying SPS controls for 8-bit/10-bit and 4:2:0/4:2:2 should return the expected `rkvdec_image_fmt`.
- Runtime signal: P and B slices with active reference lists should decode without reference-picture corruption; missing-reference debug messages indicate timestamp-to-buffer lookup failures.
- Validation signal: unsupported chroma or bit-depth combinations should be rejected through SPS try-control and start paths.
