# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/accessories/link_dp_trace.c

## Purpose
- Implements lightweight DisplayPort trace bookkeeping on `struct dc_link` for link-training attempts, failures, timestamps, link-loss counts, eDP power timing, and optional source-sequence DPCD writes.
- Provides storage-oriented helpers rather than performing link training itself.

## Important APIs/Data Structures
- `dp_trace_init()` zeroes `link->dp_trace` and marks it initialized; `dp_trace_reset()` zeroes it without restoring the initialized flag.
- `dp_trace_detect_lt_init()` and `dp_trace_commit_lt_init()` clear detection-time and commit-time training trace substructures.
- Count/result helpers update `detect_lt_trace` or `commit_lt_trace` depending on `in_detection`.
- Timestamp helpers use `dm_get_timestamp(link->dc->ctx)` for LT start/end and eDP power on/off timing.
- `dp_trace_source_sequence()` writes a debug test-mode byte to `DP_SOURCE_SEQUENCE` when driver sequence debugging is enabled.

## Control Flow
- Callers initialize or reset trace state on a link, then increment totals, update failure counts/results, and stamp start/end times around detection or commit link-training phases.
- Getter functions return pointers or scalar fields directly from `link->dp_trace`.
- Source sequence writing is guarded by a NULL link check and `link->dc->debug.enable_driver_sequence_debug` before calling `core_link_write_dpcd()`.

## Dependencies
- Includes `link_dp_trace.h` for declarations and `link/protocols/link_dpcd.h` for DPCD write support.
- Depends on `struct dc_link` containing `dp_trace`, `dc`, DPCD access context, and debug flags.
- Uses `memset`, `dm_get_timestamp()`, and DP DPCD register constant `DP_SOURCE_SEQUENCE` from the wider display stack.

## Integration Points
- Called by DP detection, commit, training, diagnostics, and eDP power flows to preserve trace state across link operations.
- Exposes counts and timestamps to logging/debug code without forcing those users to understand the nested `dp_trace` layout.
- Optional DPCD source-sequence writes integrate with external DP test/debug tooling.

## Risks
- `dp_trace_reset()` clears `is_initialized`, unlike `dp_trace_init()`, so callers must be explicit about whether they want to preserve initialization state.
- Most functions assume non-NULL `link` and `link->dc`; only `dp_trace_source_sequence()` checks `link != NULL`.
- Direct pointer return from `dp_trace_get_lt_counts()` exposes mutable internal state if callers cast away const or retain it across link lifetime changes.

## Test/Build Signals
- Build coverage comes through `LINK_ACCESSORIES` in `dc/link/Makefile`.
- Runtime signals include increasing total/fail/link-loss counters, nonzero timestamps around link training, and DPCD source-sequence writes only when debug is enabled.
