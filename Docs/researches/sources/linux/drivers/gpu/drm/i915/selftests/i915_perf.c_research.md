# Research: sources/linux/drivers/gpu/drm/i915/selftests/i915_perf.c

## Purpose
Live selftests for the i915 perf/OA stream path, especially creation of a minimal OA metrics configuration and correctness of NOA wait programming.

## Important APIs/Data Structures
- `i915_perf`, `i915_oa_config`, `i915_perf_stream`, `perf_open_properties`: perf stream and OA config structures under test.
- `alloc_empty_config()`, `destroy_empty_config()`, `get_empty_config()`: install and manage a temporary metrics set identified by `TEST_OA_CONFIG_UUID`.
- `test_stream()` and `stream_destroy()`: create/destroy a stream under `gt->perf.lock`.
- Subtests: `live_sanitycheck()`, `live_noa_delay()`, `live_noa_gpr()`.

## Control Flow
`i915_perf_live_selftests()` skips if OA metrics infrastructure is unavailable or the GT is wedged, adds a temporary empty config, runs live subtests, then removes the config. `live_sanitycheck()` verifies stream creation. `live_noa_delay()` emits timestamp writes around `stream->noa_wait` and compares GPU delay against `noa_programming_delay`. `live_noa_gpr()` fills render GPRs, executes the NOA wait batch, stores GPRs back, and checks both GPR preservation and that the context scratch page was not clobbered.

## Dependencies
Depends on GEM PM, `intel_gt`, OA perf internals, render engine lookup, ring command emission, GGTT offsets, `i915_request`, and `igt_flush_test`/selftest infrastructure.

## Integration Points
Registered as `perf` in `i915_live_selftests.h`, not in `i915_perf_selftests.h`. It exercises the same OA stream setup used by i915 perf userspace paths but with a synthetic metrics set.

## Risks
Tests are render-engine specific and skip or fail if the stream is not on `RENDER_CLASS`. Timing thresholds can be sensitive to clock conversion or NOA programming delay changes. The GPR test intentionally poisons scratch memory, so incorrect NOA save/restore storage can create clear corruption signals.

## Test/Build Signals
Runtime output reports CPU and GPU delay measurements and GPR mismatch diagnostics. Failures return `-EINVAL`, `-ENOMEM`, `-ENODEV`, or `-EIO` after wedging on timeout. Build failures indicate perf/OA internal API drift.
