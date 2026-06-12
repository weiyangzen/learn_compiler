# Research: sources/linux/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc_drv.h

## Purpose

This header defines the main MediaTek encoder device and context data structures, SoC capability data, encoding parameter state, helper accessors, wakeup helper, and logging macros used across the encoder driver.

## Important APIs/Data Structures

- `struct mtk_vcodec_enc_pdata` captures SoC-specific encoder behavior: extended messaging, bitrate limits, supported formats, core id, and 34-bit IOVA support.
- `enum mtk_encode_param` provides bit flags for queued parameter changes.
- `struct mtk_enc_params` stores bitrate, rate-control, header mode, intra/GOP periods, framerate, H.264 profile/level/max QP, and force-intra state.
- `struct mtk_vcodec_enc_ctx` is the per-open instance with V4L2 file handle, mem2mem context, queue data, state, backend handle, wait queues, controls, encode work, flush marker, colorimetry, mutex, and VPU instance pointer.
- `struct mtk_vcodec_enc_dev` is the device-wide object with V4L2/video/mem2mem devices, platform device, context list, current IRQ context, register bases, firmware handler, locks, workqueue, IRQ, PM state, capability, and debugfs state.
- `file_to_enc_ctx()`, `ctrl_to_enc_ctx()`, and `wake_up_enc_ctx()` are small cross-file helpers.

## Control Flow

- Probe fills `mtk_vcodec_enc_dev`; open fills `mtk_vcodec_enc_ctx`.
- V4L2 controls modify `mtk_enc_params`, queueing snapshots use `enum mtk_encode_param`, and worker/backend calls consume those values.
- Backend dispatch stores `enc_if` and `drv_handle` in the context.
- Interrupt paths use `curr_ctx`, `irq_status`, and `wake_up_enc_ctx()` to complete blocking backend waits.

## Dependencies

- Includes MediaTek common driver, debugfs, firmware-private, and utility headers.
- Relies on V4L2, VB2, workqueue, wait queue, mutex, and spinlock types through transitive includes.
- Format arrays referenced by pdata are defined in the platform driver source.

## Integration Points

- Shared by platform, V4L2 frontend, PM, generic backend dispatch, VPU interface, and codec backend files.
- Pdata macros `MTK_ENC_CTX_IS_EXT()` and `MTK_ENC_IOVA_IS_34BIT()` steer firmware message format and address width.
- Logging macros normalize encoder instance/device messages across files.

## Risks

- Many subsystems share `mtk_vcodec_enc_ctx`; lifetime and lock ownership must be consistent across worker, ioctl, IRQ, and release paths.
- `curr_ctx` is a single device-wide pointer, so hardware locking must prevent concurrent encode operations from conflicting.
- Pdata flags are central ABI selectors; wrong `uses_ext` or `uses_34bit` values produce firmware message mismatches.
- `param_change` bitmasks must be cleared at the right time to avoid applying stale control changes to later frames.

## Test/Build Signals

- Build validates all encoder files against the shared structures.
- Runtime tests should cover concurrent open contexts, serialized hardware access, IRQ wakeups, and per-buffer parameter-change application.
- SoC-specific tests should confirm pdata-selected format lists, bitrate ranges, and IOVA mode.
