# Research: sources/linux/tools/testing/selftests/arm64/gcs/basic-gcs.c

## Purpose
Basic nolibc Guarded Control Stack smoke test. It verifies GCS enablement, status reporting, GCSPR_EL0 reads, writable/push modes, invalid mode rejection, map_shadow_stack layout, and fork/vfork inheritance.

## Important APIs/Data Structures
Uses `gcs_set_status()` around raw `prctl` syscalls, `read_status()`, `read_gcspr_el0()`, `map_guarded_stack()`, `test_fork()`, and `test_vfork()`. The `tests[]` table maps names to callbacks. It uses GCS constants and helpers from `gcs-util.h`, especially `PR_SHADOW_STACK_*`, `SHADOW_STACK_SET_*`, `GCS_CAP_*`, `get_gcspr()`, and `chkfeat_gcs()`.

## Control Flow
`main()` skips without `HWCAP_GCS`, ensures GCS is enabled, sets the kselftest plan, and runs each callback. Individual callbacks set modes, validate status and CHKFEAT consistency, map a guarded stack and inspect marker/cap token layout, or fork/vfork and verify children can call functions and see GCS enabled.

## Dependencies
Built specially by the Makefile with nolibc, static/freestanding flags. Runtime depends on GCS hardware/kernel support, `map_shadow_stack` syscall, raw `prctl`, and kselftest helpers available under nolibc.

## Integration Points
Provides the simplest runtime validation for the GCS UAPI and helper macros used by the rest of the GCS tests.

## Risks
The hard-coded page size is 65536 because nolibc lacks `sysconf()`, so it assumes a safe maximum. Disabling GCS at the end is intentionally one-way and can affect any added code after that point. Raw syscall arguments are explicitly zeroed because the kernel validates unused prctl arguments.

## Test/Build Signals
Reports one kselftest result per entry in `tests[]` and exits through `ksft_finished()`. Skips if `HWCAP_GCS` is absent.
