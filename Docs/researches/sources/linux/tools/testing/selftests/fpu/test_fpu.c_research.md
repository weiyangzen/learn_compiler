# Research: sources/linux/tools/testing/selftests/fpu/test_fpu.c

## Purpose
Checks that kernel FPU use by the `test_fpu` debugfs helper does not clobber user-mode rounding mode or exception mask.

## Important APIs/Data Structures
Uses fenv APIs `fesetround`, `fegetround`, `feclearexcept`, `feenableexcept`, and `fegetexcept`, plus debugfs path `/sys/kernel/debug/selftest_helpers/test_fpu`.

## Control Flow
Opens the debugfs helper, reads it with default state, changes rounding to downward and reads again, enables all FPU exceptions and reads again, verifying user state after each kernel access.

## Dependencies
Requires debugfs helper from `test_fpu` kernel module and libm/fenv support.

## Integration Points
Executed many times by `run_test_fpu.sh` to increase chance of catching FPU state corruption.

## Risks
Unmasking FPU exceptions can crash a misbehaving kernel, as noted in the source. Missing helper is treated as skip-like success with `[SKIP]`.

## Test/Build Signals
Prints `[OK] test_fpu` on success, `[FAIL]` with distinct return codes for each corruption/failure mode, or `[SKIP]` when debugfs helper is inaccessible.
