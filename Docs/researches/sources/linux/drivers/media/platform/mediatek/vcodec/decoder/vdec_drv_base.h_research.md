# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/vdec_drv_base.h

## Purpose

This header defines the common decoder backend vtable used by the MediaTek V4L2 decoder frontend to call codec-specific implementations. It is the small contract that H.264, VP8, VP9, HEVC, and AV1 decoder backends must implement.

## Important APIs/Data Structures

- `struct vdec_common_if` contains four backend callbacks: `init`, `decode`, `get_param`, and `deinit`.
- `init()` receives `struct mtk_vcodec_dec_ctx *` and is expected to allocate or attach the codec-specific driver handle through the context.
- `decode()` receives the backend handle, optional bitstream memory, destination frame buffer, and resolution-change flag.
- `get_param()` multiplexes backend-specific queries through `enum vdec_get_param_type`.
- `deinit()` releases backend resources associated with the handle.

## Control Flow

- The generic decoder dispatch layer stores one `struct vdec_common_if` pointer in the V4L2 context.
- During initialization, `vdec_if_init()` chooses a backend and invokes its `init()`.
- Normal decode calls go through `decode()`, while metadata queries go through `get_param()`.
- Stream teardown calls `deinit()` and clears the context handle.

## Dependencies

- Includes `vdec_drv_if.h` for `enum vdec_get_param_type`, `struct vdec_fb`, and MediaTek decoder context declarations.
- Depends on the broader decoder frontend to supply `struct mtk_vcodec_mem` and `struct mtk_vcodec_dec_ctx` definitions through included headers.

## Integration Points

- Implemented by codec files such as VP9 stateless slice decode through exported constants like `vdec_vp9_slice_lat_if`.
- Consumed by `vdec_drv_if.c`, which wraps these callbacks with hardware power, context selection, locking, and basic alignment checks.
- Allows stateful and stateless backends to coexist behind one frontend-facing API.

## Risks

- The interface has no explicit ownership type for the backend handle; implementations and `ctx->drv_handle` must agree on lifetime.
- Callback argument meaning differs by codec, especially `bs == NULL` flush semantics and `fb == NULL` parse/header-only paths.
- Missing callback validation means malformed backend tables would fail through null function pointers.

## Test/Build Signals

- Build succeeds when all extern backend tables referenced by `vdec_drv_if.h` provide compatible callbacks.
- Runtime sanity is visible when `vdec_if_init()`, `vdec_if_decode()`, `vdec_if_get_param()`, and `vdec_if_deinit()` can operate across all enabled formats without type-specific frontend changes.
