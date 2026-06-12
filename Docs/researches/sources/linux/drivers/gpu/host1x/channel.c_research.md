# Research: sources/linux/drivers/gpu/host1x/channel.c

## Purpose
Provides generic host1x channel allocation, reference counting, submission dispatch, and stop/release logic.

## Important APIs/data structures
`host1x_channel_list_init/free()`, `host1x_channel_request()`, `host1x_channel_get()`, `host1x_channel_get_index()`, `host1x_channel_put()`, `host1x_job_submit()`, and stop helpers manage `struct host1x_channel_list` and `struct host1x_channel`.

## Control flow
Probe initializes a bitmap-backed channel array. Clients request a free channel, which is initialized by per-SoC channel ops and then given a CDMA instance. Job submission dispatches through `host1x_hw_channel_submit()`. Last put stops CDMA, deinitializes push-buffer state, and clears the allocation bitmap.

## Dependencies
Uses bitmaps, mutexes, krefs, `dev_get_drvdata()`, and operation-table wrappers from `dev.h` plus CDMA/job helpers.

## Integration points
This is the client-facing bridge from host1x bus clients to hardware submit code. It is also used by debug/status code and runtime suspend to enumerate and stop active channels.

## Risks
Allocation bitmap and kref transitions must stay synchronized. Failed hardware/CDMA initialization clears allocation state but does not fully unwind partially initialized fields, so new init paths must preserve current ordering.

## Test/build signals
Builds with exported host1x symbols. Runtime signals include free-channel allocation errors, clean channel teardown, and successful client job submission.
