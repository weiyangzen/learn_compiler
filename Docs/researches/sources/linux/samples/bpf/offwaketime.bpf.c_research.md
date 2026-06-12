# Research: sources/linux/samples/bpf/offwaketime.bpf.c

## Purpose
Measures off-CPU blocking time by pairing wakeup stack information with scheduler switch events and aggregating by waker/target stack pairs.

## Important APIs/Data Structures
Defines `struct key_t`, `struct wokeby_t`, hash maps `counts`, `start`, `wokeby`, and stack trace map `stackmap`. Programs are `waker` on `try_to_wake_up` and `oncpu` on `sched/sched_switch`.

## Control Flow
`waker` records the current command and stack id for the target PID. `oncpu` records the previous task's sleep start time, looks up the current task's sleep start, computes microsecond delta, filters tiny blocks, combines target and waker stack ids in `update_counts`, and increments aggregate time.

## Dependencies
Depends on CO-RE task reads, stack trace map support, sched tracepoint format, kprobe on `try_to_wake_up`, and BPF helpers for comm, stack id, maps, and time.

## Integration Points
Loaded by `offwaketime_user.c`, which resolves stack ids to kernel symbols and prints folded stack lines.

## Risks
Stack id collisions are possible and surfaced to userspace. Missed wakeup or start events produce incomplete attribution. Kernel tracepoint layout and BTF availability affect portability.

## Test/Build Signals
Successful attachment and nonempty `counts` map after workload/sleep interval are key runtime signals. Build produces `offwaketime.bpf.o`.
