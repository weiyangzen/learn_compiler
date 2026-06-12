# Research: sources/linux/drivers/staging/media/sunxi/cedrus/cedrus_dec.c

## Purpose
This file implements the V4L2 mem2mem `device_run` callback that turns one queued source/capture pair and its media-request controls into a hardware decode job.

## Important APIs/Data Structures
- `cedrus_device_run(void *priv)` is exported through `cedrus_m2m_ops`.
- It fills `struct cedrus_run` with `src`, `dst`, and codec-specific control pointers.
- It calls `cedrus_dst_format_set()` and dispatches to `ctx->current_codec->setup()` and `trigger()`.

## Control Flow
The function takes the next source and destination buffers, applies request controls if present, selects controls according to `ctx->src_fmt.pixelformat`, copies metadata to the destination, programs the destination format, runs codec setup, completes request controls, and either schedules a two-second watchdog plus triggers hardware or marks the job failed with `VB2_BUF_STATE_ERROR`.

## Dependencies
It depends on V4L2 mem2mem queue helpers, request control setup/completion, Cedrus control lookup helpers, codec operation callbacks, and hardware destination-format programming.

## Integration Points
`cedrus.c` installs this function as `.device_run`; `cedrus_hw.c` later completes the job from IRQ or watchdog paths. Codec setup functions in MPEG2/H.264/H.265/VP8 consume the populated `struct cedrus_run`.

## Risks
Missing required controls are not explicitly checked here; codec setup code may dereference null control pointers. Request controls are completed before hardware completion, so subsequent code must not expect request ownership after setup. The watchdog is scheduled only after successful setup; setup hangs are not covered.

## Test/Build Signals
Request-based stateless decode tests should verify one source buffer per request, control application for each codec, metadata copy to capture buffers, setup error paths, and watchdog/IRQ completion.
