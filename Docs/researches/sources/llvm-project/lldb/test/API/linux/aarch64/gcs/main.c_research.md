# Research: sources/llvm-project/lldb/test/API/linux/aarch64/gcs/main.c

## Purpose

This C inferior program creates controllable AArch64 GCS states for LLDB tests. It can enable GCS, expose helper functions for expression evaluation, create a control-protection fault, and provide nested calls that make `gcspr_el0` movement observable.

## Important APIs/Data Structures

The file defines fallback `HWCAP_GCS`, Linux shadow-stack `prctl` option constants, feature bits `PR_SHADOW_STACK_ENABLE`, `PR_SHADOW_STACK_WRITE`, and `PR_SHADOW_STACK_PUSH`, plus `PRCTL_SYSCALL_NO`. The `my_prctl` macro performs a raw syscall with register variables and `svc #0`. Important functions are `get_gcs_status()`, `change_gcs_config(bool)`, `gcs_signal()`, `test_func2()`, `test_func()`, and `main()`.

## Control Flow

`main()` exits early when GCS is unsupported, checks current GCS status, and enables it with `my_prctl` if libc has not already done so. It calls `test_func()` for register movement tests, then calls `gcs_signal()` at the breakpoint marker if GCS remains enabled. `gcs_signal()` corrupts `x30` and returns to cause a GCS fault. `change_gcs_config()` is designed for LLDB expressions: it can enable or disable feature bits, manually pushes return addresses when enabling GCS, locks features again, and returns success/failure.

## Dependencies

The program depends on Linux auxv, `prctl`, AArch64 raw syscall calling conventions, GCS system instructions such as `gcspushm` encoded with `sys #3, C7, C7, #0`, and a runtime environment with GCS support. It includes `asm/hwcap.h`, `stdbool.h`, `sys/auxv.h`, and `sys/prctl.h`.

## Integration Points

`TestAArch64LinuxGCS.py` builds this file and uses its functions as breakpoint targets and LLDB expression-call targets. The marker comment on `gcs_signal()` is used for source breakpoint placement. Register tests rely on `test_func()` and `test_func2()` to observe guarded stack pointer changes.

## Risks

The code intentionally manipulates low-level control-flow protection state. Returning after manually enabling GCS is unsafe without the explicit guarded-stack pushes in `change_gcs_config()`. Behavior may differ depending on whether libc enabled GCS before `main`, which features it locked, and where the kernel mapped the shadow stack.

## Test and Build Signals

Build success requires an AArch64 compiler that accepts the inline assembly. Runtime test signals include successful GCS enablement, nonzero status from `get_gcs_status()`, nested function calls that move `gcspr_el0`, and a deliberate control-protection SIGSEGV from `gcs_signal()` when GCS is active.
