# Research: sources/linux/tools/testing/selftests/sched_ext/rt_stall.c

## Purpose
Tests that a real-time FIFO task cannot completely stall a SCHED_EXT task when the sched_ext deadline server is supported.

## Important APIs/Data Structures
Helpers include pipe readiness signaling, CPU affinity setup, scheduler policy setup, busy-loop workload, `/proc/<pid>/stat` runtime parsing, and `sched_stress_test()`. Uses generated `rt_stall` skeleton and kselftest result helpers inside the sched_ext runner test.

## Control Flow
Setup skips if `rq.ext_server` is absent, then loads the skeleton. Run alternates four iterations with and without attaching sched_ext, forks one EXT/FAIR busy task and one SCHED_FIFO task pinned to CPU 0, waits for setup readiness, sleeps five seconds, reads runtimes, kills children, and requires the non-RT task to receive at least four percent of CPU time. EXT iterations also validate UEI is clean.

## Dependencies
Depends on root or CAP_SYS_NICE for SCHED_FIFO, CPU 0 availability, `/proc` stat fields, libbpf, generated skeleton, and kernel ext deadline server support.

## Integration Points
Registered as `rt_stall` in the sched_ext runner and paired with `rt_stall.bpf.c`.

## Risks
Timing and system load can affect runtime ratios. The test pins to CPU 0 unconditionally and may fail in restricted affinity environments.

## Test/Build Signals
Pass is all FAIR/EXT iterations meeting the minimum runtime ratio; unsupported ext server returns skip.
