# Research: sources/linux/drivers/gpu/drm/i915/selftests/igt_flush_test.c

## Purpose
Provides a common live-test cleanup check that waits for all GTs to become idle and wedges the GT on timeout to stop unsafe further testing.

## Important APIs/Data Structures
- `igt_flush_test(struct drm_i915_private *i915)`: exported helper.
- Iterates `intel_gt`, `intel_engine_cs`, and engine `preempt_timeout_ms` properties.

## Control Flow
For each GT, the helper records whether it is already wedged, computes the longest engine preemption timeout, yields with `cond_resched()`, then waits for GT idle for roughly twice the longest timeout. On timeout it logs the caller, dumps GEM trace state, wedges the GT, and returns `-EIO`.

## Dependencies
Depends on GT iteration, engine iteration, `intel_gt_wait_for_idle()`, wedging helpers, GEM trace diagnostics, and i915 driver types.

## Integration Points
Used by live test teardown in `i915_selftest.c`, live test begin/end wrappers, perf tests, and other selftests that must guarantee no GPU work leaks into the next case.

## Risks
Timeout calculation depends on engine preemption timeout properties. Wedging is deliberate but destructive for later tests on the same run. A false idle timeout can mask the original failing subtest.

## Test/Build Signals
Runtime signals include caller-specific timeout messages, GEM trace dumps, and `-EIO`. Build failures indicate GT/engine API changes.
