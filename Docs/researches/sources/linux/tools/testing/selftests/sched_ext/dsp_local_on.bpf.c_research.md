# Research: sources/linux/tools/testing/selftests/sched_ext/dsp_local_on.bpf.c

## Purpose
Implements a scheduler that validates dispatching tasks to `SCX_DSQ_LOCAL_ON | cpu` from dispatch context.

## Important APIs/Data Structures
Uses `UEI_DEFINE(uei)`, a BPF queue of pids, callbacks `dsp_local_on_select_cpu`, `dsp_local_on_enqueue`, `dsp_local_on_dispatch`, and `dsp_local_on_exit`.

## Control Flow
`select_cpu` bounces tasks to enqueue. `enqueue` stores task pids in the queue. `dispatch` pops a pid, looks up the task, chooses a target CPU, and inserts it to a local DSQ on that CPU. Exit records UEI.

## Dependencies
Depends on BPF queue maps, task lookup/release, DSQ local-on encoding, and sched_ext common BPF helpers.

## Integration Points
Paired with `dsp_local_on.c`, which attaches the scheduler briefly and expects unregister without error.

## Risks
Queue push/pop failure or stale pid lookup can trigger scheduler error. Dispatching to another CPU depends on allowed CPU masks and task liveness.

## Test/Build Signals
Runtime pass is a clean unregister UEI after attach/detach.
