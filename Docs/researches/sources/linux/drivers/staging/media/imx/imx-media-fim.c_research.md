# Research: sources/linux/drivers/staging/media/imx/imx-media-fim.c

## Purpose

`imx-media-fim.c` implements the Frame Interval Monitor used by the i.MX media capture pipeline. It monitors frame timing, either from EOF timestamps or input-capture events, and emits `V4L2_EVENT_IMX_FRAME_INTERVAL_ERROR` when averaged frame interval error exceeds configured tolerances.

## Important APIs and Data Structures

`struct imx_media_fim` stores the owning subdevice, its private control handler, normal and input-capture control clusters, spinlock-protected runtime values, averaging counters, nominal interval, last timestamp, completion used for first input-capture event, and stream state.

The public functions are `imx_media_fim_init()`, `imx_media_fim_free()`, `imx_media_fim_add_controls()`, `imx_media_fim_set_stream()`, and `imx_media_fim_eof_monitor()`. Controls include enable, average count, min/max tolerance, skip count, input-capture edge, and input-capture channel.

## Control Flow

Initialization allocates `imx_media_fim`, initializes the spinlock, and creates V4L2 custom controls. The CSI subdevice can add these controls to its own handler when the IDMAC link is active. Control changes call `fim_s_ctrl()`, validate stream-sensitive input-capture edge changes, and reset runtime state from new control values.

When streaming starts, `imx_media_fim_set_stream()` locks the enable control, resets current values, calculates the nominal frame interval from the supplied `v4l2_fract`, and optionally waits for an initial input-capture timestamp if no frames are skipped. EOF-based monitoring calls `imx_media_fim_eof_monitor()` from the CSI EOF interrupt path. `frame_interval_monitor()` skips initial frames, measures interval error in microseconds, optionally ignores out-of-range errors above max tolerance, averages over `num_avg`, and sends a subdevice event if the average exceeds minimum tolerance.

## Dependencies

This file depends on Linux time, completion, IRQ type constants, spinlocks, V4L2 controls, V4L2 subdevice events, `media/imx.h` custom event/control IDs, and `IMX_MEDIA_EOF_TIMEOUT` from `imx-media.h`.

## Integration Points

CSI owns FIM instances, adds FIM controls when the IDMAC output link is enabled, calls `imx_media_fim_set_stream()` on stream on/off, and invokes EOF monitoring on each captured frame. Event forwarding to video nodes is handled by `imx-media-dev-common.c` through the V4L2 device notify callback.

## Risks

Input-capture handling is only partially represented in this file; the actual callback path must complete `icap_first_event` and call the monitor with timestamps elsewhere or input-capture mode will not function. Timing calculations clamp very large errors to `U32_MAX` before microsecond conversion. Control values are copied under spinlock while stream state is separately protected by the V4L2 control lock, so changes to locking need care.

The inspected source contains a duplicated `fim_s_ctrl()` function header in this subset output. If present in the build input, that is a syntax/build failure.

## Test and Build Signals

Build should catch any duplicated function-header corruption. Runtime tests should subscribe to `V4L2_EVENT_IMX_FRAME_INTERVAL_ERROR`, enable FIM controls through the CSI/video node path, stream at a known frame interval, inject or simulate delayed EOF timestamps, verify event delivery, and verify that changing input-capture edge while streaming returns `-EBUSY`.
