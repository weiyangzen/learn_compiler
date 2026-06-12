# Research: sources/linux/tools/testing/selftests/sched_ext/peek_dsq.c

## Purpose
User-space harness for DSQ peek/create/destroy testing.

## Important APIs/Data Structures
Uses generated `peek_dsq` skeleton, workload pthreads, `print_observed_pids()` reading a BPF map, BSS phase fields, UEI checks, and `struct scx_test`.

## Control Flow
Setup opens and loads the skeleton. Run attaches `peek_dsq_ops`, starts worker threads that create scheduler activity, waits for BPF counters/phase fields to advance, joins workers, checks UEI, prints observed pids, validates empty-peek and post-insert peek results, and returns pass or skip depending on ksym support. Cleanup stops/join workers and destroys the skeleton.

## Dependencies
Depends on pthreads, libbpf map lookup APIs, generated skeleton, and `scx_test.h`.

## Integration Points
Registered as `peek_dsq` in the sched_ext runner and paired with `peek_dsq.bpf.c`.

## Risks
The test has timing loops waiting for BPF progress; insufficient scheduler activity or unsupported kfuncs can skip or fail. Map samples are diagnostic and may vary.

## Test/Build Signals
Pass is clean UEI plus expected BSS/map observations when peek exists; unsupported peek returns skip.
