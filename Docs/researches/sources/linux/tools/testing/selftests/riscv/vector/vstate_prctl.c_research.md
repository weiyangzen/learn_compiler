# Research: sources/linux/tools/testing/selftests/riscv/vector/vstate_prctl.c

## Purpose
This selftest validates the RISC-V vector state control `prctl()` interface. It checks behavior when vector support is absent, enabling vector state for the current task, rejecting attempts to disable an already-enabled current vector state, setting next-exec vector policy, inheritance behavior, and invalid argument handling.

## Important APIs/Data Structures
The key kernel API is `prctl(PR_RISCV_V_GET_CONTROL)` and `prctl(PR_RISCV_V_SET_CONTROL, flags)`. The test uses `PR_RISCV_V_VSTATE_CTRL_ON`, `PR_RISCV_V_VSTATE_CTRL_OFF`, and `PR_RISCV_V_VSTATE_CTRL_INHERIT`, with local shift constants for current and next policy fields. `test_and_compare_child()` sets a policy and invokes `launch_test()` against `./vstate_exec_nolibc`, comparing the child's observed control value with the expected one.

## Control Flow
Each `TEST()` case first gates on `is_vector_supported()` and `is_xtheadvector_supported()`. No-vector cases expect `EINVAL` from get/set operations. Supported-vector cases set control flags directly or through `test_and_compare_child()`, covering next-exec state with and without inheritance. The final invalid-input tests pass malformed flag values (`0xff0`, `0x3`, `0xc`) and expect `EINVAL`.

## Dependencies
The file depends on `kselftest_harness.h` for `TEST`, `EXPECT_EQ`, `SKIP`, and `TEST_HARNESS_MAIN`. It depends on `v_helpers.h` for vector feature detection and `launch_test()`. Runtime coverage also depends on the sibling executable named by `NEXT_PROGRAM`, `./vstate_exec_nolibc`.

## Integration Points
This test integrates with the RISC-V vector selftest directory and with kernel `prctl` support for `PR_RISCV_V_*` commands. It verifies the exec-time contract by launching another program rather than only inspecting the current process.

## Risks
The test is architecture and hardware sensitive: systems without standard vector or xtheadvector support intentionally skip most cases. It assumes `vstate_exec_nolibc` is built and located in the working directory. `errno` is asserted after failing `prctl()` calls, so unrelated library calls between the failure and assertion would weaken correctness if added later.

## Test/Build Signals
Success is reported through kselftest harness assertions. Expected skip signals occur when vector support does not match a test's prerequisite. Build requires RISC-V UAPI constants from system headers plus the local vector helper support.
