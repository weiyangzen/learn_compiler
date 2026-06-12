# Research: sources/linux/drivers/media/platform/qcom/iris/iris_utils.c

## Purpose
This file provides shared utility logic for resolution comparison, macroblock accounting, split-mode detection, buffer completion cleanup, synchronous HFI response waits, instance lookup, core capacity checks, and rotation tests.

## Important APIs/data structures
Important functions are `iris_res_is_less_than()`, `iris_get_mbpf()`, `iris_split_mode_enabled()`, `iris_helper_buffers_done()`, `iris_wait_for_session_response()`, `iris_get_instance()`, `iris_check_core_mbpf()`, `iris_check_core_mbps()`, and `is_rotation_90_or_270()`.

## Control flow
Capacity checks iterate `core->instances` under the core lock. `iris_wait_for_session_response()` temporarily unlocks the instance mutex while waiting for a completion, then relocks and marks the instance error on timeout. Buffer cleanup drains source or destination mem2mem queues and completes each buffer with the supplied vb2 state.

## Dependencies
It depends on runtime PM headers, V4L2 mem2mem helpers, and `iris_instance.h` fields such as formats, crop, rates, capabilities, and completions.

## Integration points
Vb2 session validation calls macroblock checks. Power and buffer code use macroblock and rotation helpers. Close/error paths and streaming failures use `iris_helper_buffers_done()`.

## Risks
`iris_get_mbpf()` uses the max of format and crop dimensions, so stale crop values can inflate resource usage. Timeout handling changes instance state to error and affects later V4L2 operations.

## Test/build signals
Runtime signals include correct rejection of aggregate MBPF/MBPS overloads, proper timeout behavior, queue cleanup after stream errors, and correct buffer-size behavior when rotation is 90/270 degrees.
