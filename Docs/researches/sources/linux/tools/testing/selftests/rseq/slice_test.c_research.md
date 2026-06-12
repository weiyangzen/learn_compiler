# Research: sources/linux/tools/testing/selftests/rseq/slice_test.c

## Purpose
Tests the rseq time-slice extension by requesting slice grants while a noise thread creates periodic CPU contention on the same CPU.

## Important APIs/Data Structures
`struct noise_params` carries busy/sleep intervals and run state. The `slice_ext` fixture and variants define total runtime, requested slice length, noise interval, sleep interval, and no-yield behavior. It uses `rseq_get_abi()`, `__rseq_register_current_thread()`, `prctl(PR_RSEQ_SLICE_EXTENSION, ...)`, `RSEQ_READ_ONCE`, `RSEQ_WRITE_ONCE`, and `__NR_rseq_slice_yield`.

## Control Flow
Setup registers rseq, enables the slice extension, pins the process to a nonzero allowed CPU, and starts a noise thread. The test loop sets `slice_ctrl.request`, spins for the configured slice duration, clears or observes request/granted state, optionally yields through the slice-yield syscall, and prints counters until the variant runtime elapses. Teardown stops and joins the noise thread.

## Dependencies
Depends on `rseq.h`, `kselftest_harness.h`, pthreads, sched affinity APIs, `prctl`, syscall numbers, and kernel support for `PR_RSEQ_SLICE_EXTENSION` and `rseq_slice_yield`.

## Integration Points
Integrates rseq ABI state with kselftest fixtures and validates scheduler/rseq cooperation under controlled CPU contention.

## Risks
Timing-sensitive assertions are mostly observational counters, so regressions may be noisy rather than hard failures. The test assumes at least one allowed CPU besides CPU 0 and relies on experimental syscall/prctl constants when headers lack them.

## Test/Build Signals
Pass/skip is reported through kselftest harness. Build requires pthread and rseq selftest support; runtime skip occurs when rseq or the slice extension is unavailable.
