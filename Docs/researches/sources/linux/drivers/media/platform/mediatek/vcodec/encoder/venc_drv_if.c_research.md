# Research: sources/linux/drivers/media/platform/mediatek/vcodec/encoder/venc_drv_if.c

## Purpose

This file implements the generic encoder backend dispatch layer. It selects the codec backend, serializes hardware access with the encoder mutex, wraps encode calls with runtime PM and clocks, sets the current IRQ context, and exposes the `venc_if_*` API used by the V4L2 frontend.

## Important APIs/Data Structures

- `venc_if_init()` selects `venc_vp8_if` or `venc_h264_if` from the capture fourcc and invokes backend init under the encoder mutex.
- `venc_if_set_param()` calls the active backend `set_param()` under the same mutex.
- `venc_if_encode()` locks the encoder, records `dev->curr_ctx`, powers/clocks hardware, calls backend `encode()`, powers/clocks down, clears `curr_ctx`, and unlocks.
- `venc_if_deinit()` calls backend `deinit()` when a driver handle exists and clears `ctx->drv_handle`.

## Control Flow

- Capture format setup initializes the backend through `venc_if_init()`.
- Stream start and queued parameter changes pass through `venc_if_set_param()`.
- Each worker encode uses `venc_if_encode()` so IRQ handler state, runtime PM, and clocks are active only around hardware work.
- Stream stop and release call `venc_if_deinit()` to free codec resources.

## Dependencies

- Backend vtable definitions from `venc_drv_base.h` and declarations from `venc_drv_if.h`.
- Hardware lock helpers from `mtk_vcodec_enc.h`.
- Encoder PM helpers from `mtk_vcodec_enc_pm.h`.
- Device IRQ spinlock and `curr_ctx` fields from `mtk_vcodec_enc_drv.h`.

## Integration Points

- Bridges V4L2 mem2mem frontend code to H.264/VP8 codec backends.
- Coordinates with `mtk_vcodec_enc_irq_handler()`, which uses `dev->curr_ctx` to wake the correct wait queue.
- Provides the PM boundary that backend code relies on for register access.

## Risks

- The error path after `mtk_vcodec_enc_pw_on()` failure jumps to unlock without clearing `dev->curr_ctx`; if power-on fails after setting current context, stale IRQ context is possible.
- `mtk_vcodec_enc_clock_on()` has no error return, so backend encode can run after a clock enable failure that was only logged.
- All backend operations are serialized by one mutex, limiting concurrency but protecting single hardware resources.
- Unsupported capture fourcc returns `-EINVAL`; frontend format filtering must keep userspace from selecting unavailable backends.

## Test/Build Signals

- Build validates backend symbols and PM helper declarations.
- Runtime tests should cover H.264 and VP8 init/set/encode/deinit, power-on failure handling, and IRQ wakeup routing through `curr_ctx`.
- Stress tests with multiple open encoder contexts should confirm mutex serialization and no current-context leakage.
