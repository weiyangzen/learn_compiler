# Research: sources/linux/drivers/gpu/drm/i915/selftests/i915_gem.c

## Purpose
Implements live GEM selftests for suspend, hibernate, stolen-memory trash simulation, resume, context request submission, and ww mutex locking behavior.

## Important APIs/data structures
Key helpers include `switch_to_context()`, `trash_stolen()`, `simulate_hibernate()`, PM phase wrappers, and `igt_gem_ww_ctx()`. Public entry point is `i915_gem_live_selftests()`.

## Control flow
Suspend and hibernate tests create a mock file/context, submit requests on all context engines, run GEM suspend or freeze flows, simulate hibernate by random-writing stolen memory through GGTT, resume GGTT/GEM/PAT state, and submit again. The ww test locks two GEM objects repeatedly and handles `-EDEADLK` backoff.

## Dependencies
Depends on GEM internal object APIs, GEM PM hooks, mock context/file helpers, GT runtime PM, GGTT suspend/resume, stolen memory resource data, PAT setup, and selftest harness macros.

## Integration points
Runs through `i915_live_subtests()` when the GT is not wedged. Exercises PM integration between GEM, GGTT, runtime PM, and context request creation.

## Risks
The stolen-memory trash path assumes GGTT aperture availability and directly maps WC IO. Suspend/hibernate simulations are CI-oriented approximations rather than full platform sleep states.

## Test/build signals
Subtests are `igt_gem_suspend`, `igt_gem_hibernate`, and `igt_gem_ww_ctx`. Failures propagate context creation/request errors, PM helper errors, ww locking errors, or post-resume request submission failures.
