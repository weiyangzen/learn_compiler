# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/send_signal_sched_switch.c

## Purpose
This serialized test stresses BPF signal sending from scheduler switch activity by spawning many short-lived worker threads while a signal-sending BPF skeleton is attached.

## Important APIs/data structures
- `sigusr1_handler()` is an empty handler installed for `SIGUSR1`.
- `THREAD_COUNT` is 100.
- `worker()` loops 1000 times calling `usleep(1)` to create scheduling activity.
- `serial_test_send_signal_sched_switch()` loads `test_send_signal_kern.skel.h`, sets `skel->bss->pid` and `skel->bss->sig`, attaches the skeleton, and joins all workers.

## Control flow
The test installs the SIGUSR1 handler, opens/loads the skeleton, records the current PID and signal number in BSS, attaches all skeleton programs, then creates 100 worker threads. The workers repeatedly sleep, causing many scheduler switches that can trigger the BPF program. The harness joins every thread and destroys the skeleton. The comment notes this can cause event loss, so the test is focused on surviving the stress path rather than counting every event.

## Dependencies
Requires generated `test_send_signal_kern` skeleton, pthreads, scheduler tracepoint attachment from the BPF side, and Unix signal handling.

## Integration points
This complements `send_signal.c` by exercising signal sending under sched-switch load. User space supplies PID/signal through BSS and relies on the BPF program's attach points from the skeleton.

## Risks
The test intentionally creates many scheduling events and may lose events; it does not assert a signal count. Thread creation failures abort to cleanup. Because signal disposition is process-wide, serialization is appropriate.

## Test/build signals
Pass requires skeleton open/load/attach and successful creation/join of the worker threads without assertion failures or crashes while SIGUSR1 delivery is enabled.
