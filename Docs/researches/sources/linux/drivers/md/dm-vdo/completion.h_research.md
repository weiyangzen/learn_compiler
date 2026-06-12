# Research: sources/linux/drivers/md/dm-vdo/completion.h

## Purpose

This header exposes the inline and out-of-line API for VDO completions. It is the shared callback contract used to move asynchronous work between VDO's CPU, logical, physical, journal, hash, packer, and metadata threads.

## Important APIs/Data Structures

- `vdo_run_completion()` is the inline dispatcher that selects `error_handler` for non-success results or `callback` otherwise.
- `vdo_initialize_completion()`, `vdo_reset_completion()`, `vdo_prepare_completion()`, and `vdo_prepare_completion_for_requeue()` define the initialization and reuse lifecycle.
- `vdo_launch_completion()`, `vdo_launch_completion_with_priority()`, `vdo_continue_completion()`, `vdo_finish_completion()`, and `vdo_fail_completion()` are the standard state-transition helpers.
- `vdo_set_completion_callback()` and `vdo_launch_completion_callback()` update the next callback target.
- `vdo_assert_completion_type()` protects container casts such as page completions or data-vio pool completions.
- `vdo_enqueue_completion()` and `vdo_requeue_completion_if_needed()` expose lower-level queue behavior for callers with special thread-affinity needs.

## Control Flow

- A caller resets or initializes a completion, sets callback/error handler/target thread/parent, then launches it.
- `vdo_continue_completion()` records a result and relaunches, preserving any previous error.
- `vdo_fail_completion()` records an error and finishes, causing final callback/error dispatch.
- `vdo_prepare_completion_for_requeue()` marks the completion so launch will enqueue even if the caller is already on the target thread.
- Completion type assertions are used before `container_of()` conversions to catch mismatched callback objects early.

## Dependencies

- Includes `permassert.h`, `status-codes.h`, and `types.h`.
- Requires `struct vdo_completion`, callback function types, thread IDs, completion types, and priority enums from shared VDO type definitions.
- The implementation is in `completion.c`, while most callers include this header through subsystem headers such as `data-vio.h` and `block-map.h`.

## Integration Points

- `data-vio.h` wraps this API with helpers such as `launch_data_vio_logical_callback()` and `launch_data_vio_allocated_zone_callback()`.
- `block-map.h` uses completion type assertions for `struct vdo_page_completion`.
- Admin and pool code use prepared completions to notify parent operations once drain/resume/release work is complete.
- Metadata and data I/O endio handlers use completions to re-enter zone-safe VDO code after block-layer callbacks.

## Risks

- The header assumes callbacks are non-null when `vdo_run_completion()` executes; callers must prepare completions correctly.
- Resetting clears `result` and `complete` but preserves type, VDO, and parent, so stale callback/error-handler/thread fields may remain unless overwritten.
- `requeue` is sticky until enqueue clears it. Incorrect use can cause unexpected queue hops or, conversely, stack-heavy inline recursion.
- Type assertions log but many casts still proceed through caller code; a mismatch is a strong sign of memory/lifecycle corruption.

## Test/Build Signals

- Build signal: inline functions must compile in all subsystem users and match the out-of-line symbols exported by `completion.c`.
- Runtime signal: completion type assertions and incomplete-state assertions identify incorrect reuse, wrong container casts, or double finish.
- Behavioral signal: error paths should call error handlers when present, while success paths call normal callbacks on the configured thread.
- Failure signal: callbacks running on wrong threads usually show up as downstream zone assertions rather than failures in this header itself.
