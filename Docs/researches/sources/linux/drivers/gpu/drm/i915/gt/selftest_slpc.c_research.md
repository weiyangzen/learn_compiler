# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_slpc.c

## Purpose
This file implements live selftests for GuC SLPC frequency control. It verifies min/max frequency requests, max-granted frequency behavior, power response, and multi-tile interaction while engines are under spinner load.

## Important APIs/data structures
- `intel_slpc_live_selftests()` is the exported entry point.
- `enum test_type` selects `VARY_MIN`, `VARY_MAX`, `MAX_GRANTED`, `SLPC_POWER`, or `TILE_INTERACTION`.
- `slpc_set_min_freq()`, `slpc_set_max_freq()`, `slpc_set_freq()`, and `slpc_restore_freq()` wrap GuC SLPC frequency APIs with host-to-GuC delay handling.
- `run_test()` is the central executor for one GT and one test type.
- `struct slpc_thread` supports parallel per-GT tile interaction testing.

## Control flow
The entry point skips wedged GTs and runs a live subtest table. Each subtest iterates GTs, and `run_test()` exits early unless GuC SLPC is active. It records current SLPC min/max, sets min to RPn, disables efficient-frequency clamping, starts a spinner on each store-dword-capable engine, runs the selected frequency or power check, stops the spinner, restores heartbeat state, restores min/max/efficient-frequency settings, flushes, and drops PM references.

Vary-min and vary-max tests step across the RPn-to-RP0 range and compare requested PUnit frequency against SLPC bounds. Max-granted forces RP0 and checks whether actual frequency reaches it or whether pcode throttling explains the miss. Power uses RAPL when available. Tile interaction runs max-granted checks concurrently on all GTs via kthread workers.

## Dependencies
- GuC SLPC APIs, i915 RPS helpers, GT PM, uncore perf-limit registers, engine heartbeat, spinners, RAPL measurement, sorting, and kthread workers.
- Uses RPS measurement helpers from the same selftest area, including `cmp_u64` and `__measure_power()` defined in `selftest_rps.c`.

## Integration points
- Validates GuC-managed frequency control, which replaces direct host RPS control on SLPC-enabled platforms.
- Exercises multi-GT/tile behavior by running concurrent frequency requests across GT instances.
- Integrates with pcode throttling diagnostics through perf-limit reason registers.

## Risks
- Host-to-GuC messages require fixed sleeps; timing or firmware delays can make tests fragile.
- Actual frequency may be throttled by pcode, media-engine limits, or platform thermal state; tests must distinguish valid throttling from SLPC failure.
- Frequency state must be restored even when subtests fail to avoid affecting later tests.

## Test/build signals
- Build signal: requires GuC SLPC, RPS, spinner, and live selftest support.
- Runtime success means requested min/max bounds are respected within frequency request units, actual frequency rises above min under load, RP0 misses are explained by perf-limit reasons, power decreases at lower frequency when measurable, and parallel GT tests return zero.
