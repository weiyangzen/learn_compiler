# Research: sources/linux/tools/testing/selftests/sched_ext/select_cpu_dfl_nodispatch.bpf.c

## Purpose
Validates `SCX_OPS_ENQ_DFL_NO_DISPATCH` behavior by preventing default select_cpu from direct-dispatching and carrying a force-local hint into enqueue.

## Important APIs/Data Structures
Defines per-task context with `force_local`, re-declares `scx_bpf_select_cpu_dfl`, callbacks select_cpu, enqueue, init_task, and struct_ops with the no-dispatch flag.

## Control Flow
`select_cpu` calls default CPU selection, stores whether CPU was changed, and returns the CPU without dispatch. `enqueue` checks the per-task flag and chooses local or global DSQ accordingly. `init_task` initializes per-task storage.

## Dependencies
Depends on sched_ext per-task storage, default CPU selection, DSQ inserts, and `SCX_OPS_ENQ_DFL_NO_DISPATCH` semantics.

## Integration Points
Paired with `select_cpu_dfl_nodispatch.c`, which expects BSS evidence of local enqueue behavior.

## Risks
Per-task context lookup failures call scheduler error. Behavior depends on default selector returning a changed CPU under workload.

## Test/Build Signals
Pass requires userspace to observe local path use.
