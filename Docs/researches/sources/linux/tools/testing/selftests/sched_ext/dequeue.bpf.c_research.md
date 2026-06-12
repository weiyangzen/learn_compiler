# Research: sources/linux/tools/testing/selftests/sched_ext/dequeue.bpf.c

## Purpose
Implements a multi-scenario sched_ext BPF scheduler to validate `ops.dequeue()` semantics for direct dispatch, user DSQs, internal BPF queueing, and scheduler-change dequeues.

## Important APIs/Data Structures
Important state includes `test_scenario`, counters `enqueue_cnt`, `dequeue_cnt`, `dispatch_dequeue_cnt`, `change_dequeue_cnt`, `bpf_queue_full`, per-task context with state and enqueue sequence, and a BPF queue map. Callbacks include select, enqueue, dequeue, dispatch, init_task, init, and exit.

## Control Flow
Depending on scenario 0-6, tasks are dispatched from `select_cpu` or `enqueue` to local/global DSQs, a shared user DSQ, or an internal BPF queue. `dequeue` validates which paths should or should not call it and distinguishes regular dispatch dequeue from `SCX_DEQ_SCHED_CHANGE`. Dispatch consumes the internal queue or shared DSQ and moves tasks to local/global queues.

## Dependencies
Depends on sched_ext DSQ APIs, BPF queue maps, task storage through `p->scx` context, `SCX_OPS_ENQ_LAST`, and UEI recording.

## Integration Points
Paired with `dequeue.c`, which runs all scenarios, forks workloads, hammers affinity changes, and checks counter deltas.

## Risks
This is state-machine heavy: incorrect transitions can produce false scheduler errors. The BPF queue can fill, changing fallback behavior. Property-change dequeues are inherently race-sensitive.

## Test/Build Signals
Runtime pass is UEI `SCX_EXIT_UNREG` and expected counter relationships per scenario.
