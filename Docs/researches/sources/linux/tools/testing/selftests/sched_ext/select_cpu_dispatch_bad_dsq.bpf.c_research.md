# Research: sources/linux/tools/testing/selftests/sched_ext/select_cpu_dispatch_bad_dsq.bpf.c

## Purpose
Negative scheduler that direct-dispatches from `select_cpu` to an invalid DSQ id.

## Important APIs/Data Structures
Uses `UEI_DEFINE(uei)`, `select_cpu_dispatch_bad_dsq_select_cpu`, exit callback, and struct_ops object.

## Control Flow
`select_cpu` always calls `scx_bpf_dsq_insert()` with bogus DSQ id `0xcafef00d`; exit records UEI.

## Dependencies
Depends on sched_ext DSQ validation and UEI.

## Integration Points
Paired with `select_cpu_dispatch_bad_dsq.c`, which expects `SCX_EXIT_ERROR`.

## Risks
The test requires select_cpu to be invoked after attach. If workload does not trigger it, error may not appear.

## Test/Build Signals
Pass for the pair is observing scheduler error exit.
