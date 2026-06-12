# Research: sources/linux/tools/testing/selftests/arm64/gcs/gcs-locking.c

## Purpose
Tests Guarded Control Stack mode locking semantics: which bits can be locked, whether locked modes can be disabled, and whether unlocked modes remain mutable.

## Important APIs/Data Structures
Uses `kselftest_harness` tests and fixtures. `my_syscall2()` performs raw `prctl` syscalls with zeroed unused arguments. The `valid_modes` fixture variants cover enable, enable+write, enable+push, and enable+write+push combinations.

## Control Flow
`main()` skips if GCS is unsupported or already enabled, then runs the harness. `TEST(lock_all_modes)` locks all bits. Fixture tests set modes, lock them, assert disabling locked bits returns `-EBUSY`, assert enabling after pre-locking is rejected, and assert other modes can still be changed.

## Dependencies
Depends on GCS HWCAP, `sys/prctl.h`, `kselftest_harness.h`, and constants from `gcs-util.h`.

## Integration Points
Validates `PR_LOCK_SHADOW_STACK_STATUS`, complementing `basic-gcs.c` mode-setting tests.

## Risks
The test requires GCS to be unconfigured at entry; if a dynamic loader or parent process already enabled GCS, it skips. Raw syscall return values are negative errno values, so assertions depend on that calling convention.

## Test/Build Signals
Harness output gives per-variant pass/fail. A skip occurs if GCS is missing or already enabled.
