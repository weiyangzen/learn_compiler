# Research: sources/linux/tools/perf/arch/x86/tests/amd-ibs-period.c

## Purpose
- Exercises AMD IBS Fetch and Op sample-period constraints, config encodings, ioctl period updates, frequency rejection, and L3MissOnly behavior.

## Important APIs/Data Structures
- `test__amd_ibs_period()` is the perf test entry point.
- `fetch_prepare_attr()` and `op_prepare_attr()` build `perf_event_attr` objects for IBS PMUs.
- `rb_read()`, `rb_skip()`, and `rb_drain_samples()` consume mmaped perf ring-buffer records and validate `PERF_SAMPLE_PERIOD` values.
- `ibs_config_test()`, `ibs_period_constraint_test()`, `ibs_ioctl_test()`, `ibs_freq_neg_test()`, and `ibs_l3missonly_test()` cover the major behavioral groups.
- Static config tables encode expected success/failure and normalized period values for Fetch and Op PMUs.

## Control Flow
- The entry point reads page size and max sample rate, locates `ibs_fetch` and `ibs_op`, skips non-AMD or older-than-6.15 kernels, pins to CPU0, then runs each subtest group.
- Config and period tests open raw perf events on CPU0, mmap the ring buffer, enable events, run dummy workloads, drain samples, and compare observed periods.
- Ioctl tests open an event and verify whether `PERF_EVENT_IOC_PERIOD` accepts or rejects each requested period.
- The L3MissOnly test runs `perf bench sched messaging` under taskset to generate workload and then checks sampled periods stay above hardware minimums.

## Dependencies
- Depends on AMD IBS PMUs named `ibs_fetch` and `ibs_op`, Linux perf_event_open, mmaped perf ring buffers, ioctl controls, and CPU affinity APIs.
- Reads `/proc/sys/kernel/perf_event_max_sample_rate` and kernel version from `uname()`.
- Uses the current perf executable path for the bench workload.

## Integration Points
- Registered in the x86 architecture test suite as an exclusive AMD IBS sample period test.
- Validates kernel IBS driver behavior through user-space perf event ABI rather than internal driver hooks.

## Risks
- The test is hardware- and kernel-version-specific and intentionally skips unsupported environments.
- Ring-buffer parsing assumes samples contain only `PERF_SAMPLE_PERIOD` after the header.
- Dummy executable-memory workload and benchmark workload can be affected by security policy, CPU isolation, or system load.
- Kernel sample-rate changes after startup can affect expected frequency-mode failures.

## Test/Build Signals
- Build signal is successful x86 perf test compilation with AMD IBS support.
- Runtime pass returns `TEST_OK`; unsupported CPU, PMUs, or kernel version return `TEST_SKIP`.
- Debug output labels each IBS config, period, ioctl, frequency, and L3MissOnly case as `Ok` or `Fail`.
