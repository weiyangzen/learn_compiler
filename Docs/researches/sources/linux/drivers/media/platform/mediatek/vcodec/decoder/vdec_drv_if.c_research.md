# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/vdec_drv_if.c

## Purpose

This file is the generic decoder dispatch wrapper for MediaTek V4L2 decoder contexts. It selects the codec backend from the requested fourcc, manages hardware enable/disable around backend calls, validates DMA alignment for decode inputs, and exposes the frontend API declared in `vdec_drv_if.h`.

## Important APIs/Data Structures

- `vdec_if_init()` selects `ctx->dec_if`, assigns `ctx->hw_id`, powers the selected hardware block, and invokes the backend `init()`.
- `vdec_if_decode()` validates bitstream and frame-buffer DMA alignment, sets the current hardware context, calls backend `decode()`, and clears the current context.
- `vdec_if_get_param()` serializes backend parameter queries with `mtk_vdec_lock()` and `mtk_vdec_unlock()`.
- `vdec_if_deinit()` powers hardware, calls backend `deinit()`, and clears `ctx->drv_handle`.
- Backend tables such as `vdec_vp9_slice_lat_if` are declared in the interface header and selected by fourcc.

## Control Flow

- Initialization switches on V4L2 pixel format. Stateful formats map to single-core backends, while stateless H.264/VP9/HEVC/AV1 select slice or multi-core backends and LAT/core `hw_id` depending on platform data.
- Decode rejects unaligned bitstream DMA addresses unless 64-byte aligned and frame buffers unless Y/C addresses are 512-byte aligned.
- Decode fails with `-EIO` if no backend handle exists, then enables hardware, marks the current context, dispatches to the codec backend, clears the context, and disables hardware.
- Deinit is a no-op without a backend handle; otherwise it mirrors the power wrapper used during initialization.

## Dependencies

- Depends on `ctx->dev->vdec_pdata` for hardware architecture, subdevice support, and hardware enable/disable behavior.
- Uses MediaTek decoder PM helpers from `mtk_vcodec_dec_pm.h`.
- Uses V4L2 fourcc definitions to route formats.
- Consumes backend vtables from `vdec_drv_base.h` and declarations in `vdec_drv_if.h`.

## Integration Points

- Called by the V4L2 decoder frontend when userspace sets formats, queues decode work, queries stream metadata, or closes a stream.
- Bridges frontend state in `struct mtk_vcodec_dec_ctx` to backend-specific handles stored in `ctx->drv_handle`.
- Coordinates with interrupt handling through `mtk_vcodec_set_curr_ctx()`, which lets IRQ paths find the active context for the selected hardware block.

## Risks

- Format-to-backend routing is a central compatibility point; new formats or architectures require matching backend declarations and correct `hw_id` selection.
- Alignment checks are hard requirements for hardware DMA; callers that pass unaligned imported buffers fail before firmware sees the frame.
- Hardware is enabled before backend init/deinit, so backend code can assume registers/firmware access but also relies on balanced power calls.
- `vdec_if_get_param()` does not enable hardware, so backends that require powered hardware for queries must handle that explicitly or rely on firmware state availability.

## Test/Build Signals

- Build catches missing backend symbols for any extern tables selected in the switch.
- Format negotiation tests should verify each supported fourcc reaches the expected backend and hardware id.
- Decode tests should include unaligned DMA-negative cases and normal aligned buffers.
- Runtime logs around hardware enable, current-context assignment, and IRQ completion indicate successful wrapper/backend integration.
