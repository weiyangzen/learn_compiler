# Research: sources/linux/tools/testing/selftests/sched_ext/select_cpu_dfl.bpf.c

## Purpose
Implements a scheduler validating default `ops.select_cpu()` direct dispatch behavior with an enqueue callback.

## Important APIs/Data Structures
Defines task-name check for `select_cpu` workloads, BSS `saw_local`, `select_cpu_dfl_enqueue`, and struct_ops `select_cpu_dfl_ops`.

## Control Flow
`enqueue` inspects idle cpumask state and whether the task appears to have been local-dispatched by default selection. It records unexpected local observations and then inserts tasks into the global DSQ.

## Dependencies
Depends on sched_ext default select_cpu behavior, idle cpumask helpers, BPF string compare, and global DSQ insert.

## Integration Points
Paired with `select_cpu_dfl.c`, which forks workload children and asserts `saw_local` remains false.

## Risks
The test depends on task command names and idle state at enqueue time. Workload names must still match the BPF prefix check.

## Test/Build Signals
Pass requires userspace to see no local direct dispatch under this default configuration.
