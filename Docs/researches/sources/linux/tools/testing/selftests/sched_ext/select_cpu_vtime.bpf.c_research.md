# Research: sources/linux/tools/testing/selftests/sched_ext/select_cpu_vtime.bpf.c

## Purpose
Tests direct vtime dispatch from `ops.select_cpu()` and verifies enqueue flags/vtime are preserved until dispatch consumption.

## Important APIs/Data Structures
Defines global `vtime_now`, volatile `consumed`, helper `task_vtime()`, callbacks select_cpu, dispatch, running, stopping, enable, and init, plus `select_cpu_vtime_ops`.

## Control Flow
`select_cpu` picks an idle CPU, clears idle state, and inserts the task into a vtime DSQ using task vtime. `dispatch` moves from that DSQ and marks `consumed`. Running/stopping update global and per-task vtime based on slice usage and weight. Init creates the vtime DSQ.

## Dependencies
Depends on sched_ext vtime DSQ APIs, task weight scaling helpers, idle CPU helpers, and per-task `scx.dsq_vtime` state.

## Integration Points
Paired with `select_cpu_vtime.c`, which checks `consumed` changes after scheduler attach.

## Risks
Vtime accounting is subtle; incorrect slice or weight math can reorder tasks. The test only asserts consumption occurred, not full fairness.

## Test/Build Signals
Pass is userspace observing `consumed` after attach/run.
