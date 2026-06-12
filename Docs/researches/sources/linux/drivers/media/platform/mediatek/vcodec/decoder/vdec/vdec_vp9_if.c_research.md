# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_vp9_if.c

## Purpose
This file implements the legacy MediaTek VP9 decoder interface. It manages VP9 reference-counted frame buffers, super-frame sub-frame buffers, segmentation and motion-vector working memory, firmware/VSI state, and display/free buffer lists around VPU decode transactions.

## Important APIs and Data Structures
- Exported interface: `vdec_vp9_if`.
- Entry points: `vdec_vp9_init()`, `vdec_vp9_decode()`, `vdec_vp9_get_param()`, and `vdec_vp9_deinit()`.
- `struct vdec_vp9_vsi` is the large shared AP/VPU state for super-frame parsing, frame dimensions, compressed buffer sizes, show-frame flags, reference maps, frame refs, MV buffer, and segmentation buffer.
- `struct vdec_vp9_inst` owns working buffers, framebuffer lists, current capture buffer, VPU instance, total frame count, and the DMA-allocated instance memory block.
- Reference helpers maintain `frm_bufs`, `ref_frm_map`, super-frame reference buffers, and display/free/use lists.

## Control Flow
Initialization allocates the instance itself from MediaTek codec memory, initializes `IPI_VDEC_VP9`, maps the VSI, sets a firmware show-frame control bit, and initializes framebuffer lists. Decode treats both `bs == NULL` and `fb == NULL` as EOS/reset. For normal input it loops over a possibly multi-frame VP9 super frame, seeds firmware input words from the bitstream, backs up super-frame footer bytes before first parse, copies sub-frame payloads for later subframes, clears segmentation data when requested, starts firmware, optionally triggers the decoder a second time, validates firmware-populated indices, allocates working buffers on resolution change, selects either a temporary super-frame reference buffer or the caller capture buffer, registers it in use/reference lists, handles show-existing-frame reference count changes, fixes firmware-local frame-ref pointers back to AP pointers, exits early on resolution change, waits for decode completion, swaps reference/display buffers, and repeats until the last sub-frame.

## Dependencies
The file depends on MediaTek VPU decode APIs, MediaTek memory allocation, list management, `mtk_vcodec_wait_for_done_ctx()`, decoder capability flags for max resolution, and firmware-populated VP9 VSI semantics. It does not use V4L2 stateless VP9 controls; firmware parses the bitstream.

## Integration Points
`vdec_vp9_if` is consumed by the common decoder framework for VP9. Display and free buffers are returned through `GET_PARAM_DISP_FRAME_BUFFER` and `GET_PARAM_FREE_FRAME_BUFFER`. Picture and crop info are derived from firmware-updated VSI dimensions and compressed-frame buffer size fields. Reset reinitializes firmware and restores MV/segmentation buffer addresses into the VSI.

## Risks
Firmware-populated indices are safety-sensitive; `validate_vsi_array_indexes()` checks only a subset before array use. Super-frame temporary buffers allocate separate Y/C memory and must be freed or marked unused correctly. The code copies show-existing-frame data into the current capture buffer when sizes allow, which can fail after resolution changes. It reads initial 12 bytes from the bitstream without local size validation. Reference counting and list transitions are complex and can leak or double-free buffers if firmware flags are inconsistent.

## Test/Build Signals
Build signals require MediaTek VPU and decoder list types. Runtime signals include successful VPU init, working-buffer allocation on resolution change, valid index validation, no super-frame list-full errors, correct display/free buffer retrieval, decode success IRQ status, and clean reset/flush. Tests should include single frames, super frames with multiple subframes, show-existing-frame, resolution changes, 4K-disabled capability limits, segmentation reset behavior, invalid firmware indices, decode timeouts, and EOS reset.
