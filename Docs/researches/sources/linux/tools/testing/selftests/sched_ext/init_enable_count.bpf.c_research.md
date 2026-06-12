# Research: sources/linux/tools/testing/selftests/sched_ext/init_enable_count.bpf.c

## Purpose
Counts sched_ext task lifecycle callbacks to validate init, exit, enable, disable, fork, and transition accounting.

## Important APIs/Data Structures
BSS counters include `init_task_cnt`, `exit_task_cnt`, `enable_cnt`, `disable_cnt`, `init_fork_cnt`, and `init_transition_cnt`. Callbacks are `cnt_init_task`, `cnt_exit_task`, `cnt_enable`, and `cnt_disable`.

## Control Flow
`init_task` increments total init count and classifies the init as fork or transition from callback args. Exit, enable, and disable callbacks increment their corresponding counters. The struct_ops object exposes these callbacks under `init_enable_count_ops`.

## Dependencies
Depends on sched_ext task lifecycle callback arguments and atomic counter increments.

## Integration Points
Paired with `init_enable_count.c`, which forks tasks before and after scheduler attachment and validates counter relationships in global and partial-switch modes.

## Risks
Counter expectations depend on task state transitions and fork timing. Atomic increments avoid races but do not make test timing deterministic by themselves.

## Test/Build Signals
Runtime pass is userspace observing counters at or above expected thresholds.
