# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/timer.c

## Purpose
This file exercises BPF timer correctness across normal callbacks, async cancellation, stress races, NMI/perf-event contexts, verifier failure cases, and interrupt-context reporting.

## Important APIs/data structures
Entry points include `serial_test_timer()`, `serial_test_timer_stress()`, `serial_test_timer_stress_async_cancel()`, `serial_test_timer_async_cancel()`, `serial_test_timer_stress_nmi_*()`, and `test_timer_interrupt()`. It uses generated skeletons `timer.skel.h`, `timer_failure.skel.h`, and `timer_interrupt.skel.h`, `bpf_prog_test_run_opts()`, `bpf_program__attach_perf_event()`, pthreads, fork/wait, and `perf_event_open()`.

## Control flow
`test_timer()` opens and loads the timer skeleton, handles `EOPNOTSUPP` as skip, runs a supplied test function, and destroys the skeleton. The base `timer()` attaches programs, runs `test1`, detaches, waits briefly, and validates callback counters, pinned callback execution, error status, and completion flags. `timer_cancel_async()` runs the async-cancel success path and checks no errors. Stress tests run the `race` program from multiple threads with or without async cancel. NMI tests fork a CPU-burning child, attach the selected BPF program to a hardware perf event for that child, wait for work to complete, and assert NMI hit counters. `test_timer_interrupt()` loads a separate skeleton, runs the timer interrupt program, and checks interrupt-state BSS fields.

## Dependencies
The file depends on perf events, pthreads, fork/wait, scheduler headers, libbpf test-run APIs, and generated timer skeletons. NMI paths require `PERF_COUNT_HW_CPU_CYCLES`; unsupported hardware is converted to skip.

## Integration points
The serial test names are invoked by the selftest runner. The file also runs all programs in `timer_failure` through `RUN_TESTS(timer_failure)`, integrating verifier-negative coverage with runtime timer checks.

## Risks
Timer behavior is timing-sensitive: short `usleep()` waits must be enough for callbacks but not so long that tests become slow. Stress and NMI tests depend on scheduler behavior and perf availability. Cleanup must close perf descriptors and reap children on early failure.

## Test/build signals
Passing signals include expected callback counters (`callback_check`, `callback2_check`, `bss_data`, `abs_data`, `pinned_callback_check`), zero error fields, expected `ok` bits, positive NMI hit counters, and successful `timer_failure` negative tests. `EOPNOTSUPP` on timer load or missing perf cycles produces skips.
