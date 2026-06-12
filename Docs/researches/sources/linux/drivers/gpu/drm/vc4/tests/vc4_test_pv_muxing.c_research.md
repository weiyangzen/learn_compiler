# Research: sources/linux/drivers/gpu/drm/vc4/tests/vc4_test_pv_muxing.c

## Purpose
Implements KUnit suites that verify VC4/VC5 pixel-valve to HVS FIFO muxing constraints, invalid combinations, and regressions around stable FIFO assignment.

## Important APIs/Data Structures
- `pv_muxing_param` parameterizes output combinations, mock device type, and constraint checker.
- Constraint tables encode allowed encoder-to-channel mappings for VC4 and VC5.
- `drm_vc4_test_pv_muxing()` validates successful combinations and assigned channels.
- `drm_vc4_test_pv_muxing_invalid()` expects invalid combinations to fail atomic check.
- Additional VC5 bug tests verify subsequent CRTC enable, avoiding excess CRTC state, and stable FIFO assignment after disabling outputs.

## Control Flow
- Each parameterized test allocates a mock device, creates an atomic state, enables requested outputs with EDEADLK retry handling, runs `drm_atomic_check_only()`, then inspects VC4 CRTC and HVS global state.
- Bug regression tests commit an initial checked state with `drm_atomic_helper_swap_state()` and then verify later atomic checks preserve or isolate FIFO/CRTC state as expected.

## Dependencies
- Depends on DRM atomic helpers, DRM KUnit helpers, VC4 HVS global state, VC4 mock device/output helpers, and KUnit parameterized tests.

## Integration Points
- Registered through `kunit_test_suites()` and included by the VC4 Makefile under `CONFIG_DRM_VC4_KUNIT_TEST`.

## Risks
- The long parameter tables are the behavioral contract; missing a hardware-valid combination reduces coverage.
- Tests assume mock topology and encoder constraints match hardware generations.

## Test/Build Signals
- Test signals are passing suites named `vc4-pv-muxing-combinations`, `vc5-pv-muxing-combinations`, and `vc5-pv-muxing-bugs`.
