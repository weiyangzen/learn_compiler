# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_vp8_if.c

## Purpose
This file implements the legacy stateful MediaTek VP8 decoder interface. It drives the VPU and VP8 hardware registers, preserves segmentation and coefficient table state across frames, manages frame-buffer lists, and exposes display/free buffers through the common decoder interface.

## Important APIs and Data Structures
- Exported interface: `vdec_vp8_if`.
- Entry points: `vdec_vp8_init()`, `vdec_vp8_decode()`, `vdec_vp8_get_param()`, and `vdec_vp8_deinit()`.
- `struct vdec_vp8_inst` stores current frame, framebuffer node lists, working buffer, hardware register bases, frame count, VPU instance, and VSI pointer.
- `struct vdec_vp8_vsi` carries firmware decode info, picture info, coefficient table, segmentation buffer, and load-data flag.
- Register helpers read/write VP8 segmentation data, enable hardware read/write mode, and store/load decode tables.

## Control Flow
Initialization allocates the instance, initializes the VPU with `IPI_VDEC_VP8`, initializes framebuffer lists, allocates a fixed-size working buffer, and maps hardware register bases. Decode treats `bs == NULL` as flush/reset and moves use-list buffers to free. Normal decode records bitstream and output DMA addresses in the VSI, writes segmentation data to hardware, enables hardware read/write mode, stores the coefficient table, extracts header bytes for firmware, and calls `vpu_dec_start()`.

If firmware reports `wait_key_frame`, a start error can be ignored. If resolution changed, the current framebuffer is returned to free list and the caller is notified. Otherwise the driver waits for decode interrupt, reloads the coefficient table if requested, moves reference/display buffers between lists in `vp8_dec_finish()`, reads segmentation data back, and calls `vpu_dec_end()`. `get_param` returns display/free buffers, picture/crop info, or the fixed DPB size.

## Dependencies
The file depends on MediaTek VPU decode APIs, hardware register access through `mtk_vcodec_get_reg_addr()` and MMIO `readl/writel`, `mtk_vcodec_wait_for_done_ctx()`, MediaTek memory allocation helpers, and the common decoder context. Firmware handles VP8 syntax parsing and populates the VSI.

## Integration Points
The decoder framework calls `vdec_vp8_if` for legacy VP8 decode. The file owns framebuffer list transitions and returns frames to the higher layer through `GET_PARAM_DISP_FRAME_BUFFER` and `GET_PARAM_FREE_FRAME_BUFFER`. Hardware register base setup ties this backend directly to the MediaTek VDEC register map.

## Risks
The framebuffer list code assumes an available node exists when moving current buffers; list exhaustion would be serious. Decode uses bytes 6 through 9 of the bitstream without checking minimum size. The interrupt wait result is not checked before continuing to table load and finish processing. Hardware register programming is tightly coupled to this VP8 engine generation. Errors after partially moving lists can produce buffer ownership confusion.

## Test/Build Signals
Build signals require VP8 register identifiers and MediaTek VPU support. Runtime signals include successful working-buffer allocation, valid register base mapping, no wait-key-frame stalls after a key frame, correct segmentation/table preservation, display/free buffer return, and clean reset on flush. Tests should include first key frame, inter frames, hidden frames, resolution change, malformed short bitstreams, VPU start failure, interrupt timeout, and buffer-list recycling.
