# Research: sources/linux/tools/testing/selftests/drivers/gpu/drm_mm.sh

## Purpose
is a minimal kselftest wrapper that loads the `test-drm_mm` module so the DRM memory-manager in-kernel test can execute through the selftests harness.

## Important APIs/Data Structures
- This file is intentionally small; its main API surface is the script or Makefile entry point consumed by the kselftest harness.

## Control Flow
Runs `modprobe test-drm_mm`; kselftest result is determined by module load success and the in-kernel module test output.

## Dependencies
- `modprobe`

## Integration Points
Integrates kselftest script execution with in-kernel GPU test modules loaded through `modprobe`.

## Risks
GPU wrappers depend on optional in-kernel test modules being built and loadable; a missing module or lack of permissions appears as wrapper failure even though there is little local logic.

## Test/Build Signals
Runtime signal is shell kselftest output from `log_test`, `check_err`, `ksft_*`, or module load status; many scripts must be run as root under the kselftest harness.
