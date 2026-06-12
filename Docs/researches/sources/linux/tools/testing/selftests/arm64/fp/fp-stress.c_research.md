# Research: sources/linux/tools/testing/selftests/arm64/fp/fp-stress.c

## Purpose
Stress orchestrator for arm64 floating-point context-switch tests. It starts many child workloads covering FPSIMD, kernel crypto FP users, SVE, streaming SVE, ZA, and ZT, then monitors output and process status while periodically signaling children.

## Important APIs/Data Structures
`struct child_data` tracks child name, PID, stdout pipe, buffered output, exit state, and status. Key helpers are `child_start()`, `child_output_read()`, `child_cleanup()`, `start_fpsimd()`, `start_kernel()`, `start_sve()`, `start_ssve()`, `start_za()`, `start_zt()`, and `probe_vls()`. It uses `epoll`, `fork`, `execl`, `prctl(PR_SVE_SET_VL/PR_SME_SET_VL)`, auxv HWCAP probing, and kselftest reporting.

## Control Flow
`main()` parses `--timeout`, detects CPUs and supported vector lengths, computes a test plan, creates a startup pipe to synchronize children, installs signal handlers, and forks one or more workload binaries per CPU and supported VL. The main loop drains child stdout through epoll, waits until all children have emitted startup output, then sends periodic `SIGUSR1` tickles until the timeout or termination. Cleanup sends `SIGTERM`, drains logs, waits for children, and emits one kselftest result per child.

## Dependencies
Depends on sibling executables `fpsimd-test`, `kernel-test`, `sve-test`, `ssve-test`, `za-test`, and `zt-test`. It relies on `asm/hwcap.h`, `asm/sigcontext.h` vector length macros, and `kselftest.h`.

## Integration Points
Acts as a higher-level stress entry point for the standalone assembly tests and `kernel-test`. The inherited SVE/SME VL selected before `exec()` configures the child binaries.

## Risks
The process count scales with CPU count and VL count, so large systems can create many children. Timeout accounting is based on quiet epoll intervals, not wall-clock runtime. A child that never prints startup output is treated as not started, which can delay meaningful stress on slow emulation.

## Test/Build Signals
Reports a kselftest plan equal to the number of child workloads. Passing requires every child to produce output, survive until cleanup, and exit cleanly after termination.
