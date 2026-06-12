# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-kthread-touch.c

## Purpose
`vivid-kthread-touch.c` provides the touch capture generator thread. It schedules touch buffers at `timeperframe_tch_cap`, fills them with synthetic touch data, completes request controls, and handles start/stop lifecycle.

## Important APIs/Data Structures
Public functions are `vivid_start_generating_touch_cap()` and `vivid_stop_generating_touch_cap()`. Internals include `vivid_thread_touch_cap()` and `vivid_thread_tch_cap_tick()`. Key data structures are `struct vivid_dev`, `struct vivid_buffer`, the `touch_cap_active` list, `ctrl_hdl_touch_cap`, sequence/timing fields, and `kthread_touch_cap`.

## Control Flow
Start initializes the sequence start and launches `%s-tch-cap` if needed. The thread repeatedly freezes/stops cooperatively, takes the device mutex, computes due buffer count from jiffies and `timeperframe_tch_cap`, updates sequence counters, dequeues one active touch buffer, calls `vivid_fillbuff_tch()`, completes the request, marks the buffer done, and sleeps until the next frame. Stop clears streaming, returns queued buffers with error state, stops the kthread, and clears the pointer.

## Dependencies
It depends on freezer and jiffies kernel APIs, `vivid-core.h`, `vivid-kthread-touch.h`, and `vivid-touch-cap.h`. It uses vb2 completion, V4L2 request control helpers, mutexes, spinlocks, and timing helpers available through vivid/core includes.

## Integration Points
Called from touch capture vb2 queue start/stop callbacks in `vivid-touch-cap.c`. Data generation is delegated to `vivid_fillbuff_tch()`.

## Risks
The resync branch sets `dev->cap_seq_resync = false` and JIFFIES_RESYNC branch assigns `dev->cap_seq_offset`, while the surrounding logic uses touch-specific fields; this looks inconsistent and is a likely maintenance hazard. Timestamp assignment happens after `vb2_buffer_done()`. The `dropped_bufs` argument is computed but unused by the tick helper.

## Test/Build Signals
Build signals include missing touch fields or request/vb2 APIs. Runtime signals include touch capture streaming at expected frame intervals, monotonic sequence values, stop returning active buffers, and resync behavior after timing changes or long uptime.
