# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/accessories/link_dp_trace.h

## Purpose
- Declares the DisplayPort trace helper interface for `struct dc_link` bookkeeping.
- Allows detection, training, power, and diagnostic code to update or query trace fields without depending on implementation details in `link_dp_trace.c`.

## Important APIs/Data Structures
- Initialization/reset APIs: `dp_trace_init()`, `dp_trace_reset()`, and `dp_trace_is_initialized()`.
- Detection/commit trace setup APIs: `dp_trace_detect_lt_init()` and `dp_trace_commit_lt_init()`.
- Counter/result APIs: `dp_trace_link_loss_increment()`, `dp_trace_lt_fail_count_update()`, `dp_trace_lt_total_count_increment()`, `dp_trace_lt_result_update()`, and `dp_trace_get_lt_counts()`.
- Logging/timestamp APIs: `dp_trace_set_is_logged_flag()`, `dp_trace_is_logged()`, `dp_trace_set_lt_start_timestamp()`, `dp_trace_set_lt_end_timestamp()`, and `dp_trace_get_lt_end_timestamp()`.
- eDP/debug APIs: `dp_trace_set_edp_power_timestamp()`, power timestamp getters, and `dp_trace_source_sequence()`.

## Control Flow
- The header has no executable flow; it defines the calls that link-training code can place around detection and commit operations.
- The `in_detection` boolean consistently selects detection trace versus commit trace state for shared helper names.

## Dependencies
- Includes `link_service.h`, which provides `struct dc_link`, `struct dp_trace_lt_counts`, and link-training result definitions used in prototypes.
- Requires the implementation object `link_dp_trace.o` to be included through the link Makefile.

## Integration Points
- Used by DP link code that tracks training attempts, failure counts, and timestamps for diagnostics.
- `dp_trace_source_sequence()` is an integration point with DPCD debug/test hooks.

## Risks
- Prototype drift from `link_dp_trace.c` will produce build failures.
- The many boolean-selected APIs are easy to call with the wrong phase, mixing detection and commit trace statistics.
- Callers must ensure link lifetime and initialization state before storing or querying trace data.

## Test/Build Signals
- Building the link accessories object validates all declarations against the implementation.
- Runtime tests should verify separate detection and commit counters/timestamps and ensure eDP power timestamp getters reflect the last set calls.
