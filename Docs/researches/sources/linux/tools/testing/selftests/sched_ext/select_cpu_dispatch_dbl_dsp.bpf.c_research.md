# Research: sources/linux/tools/testing/selftests/sched_ext/select_cpu_dispatch_dbl_dsp.bpf.c

## Purpose
Negative scheduler that dispatches the same task twice from `select_cpu` to verify double-dispatch detection.

## Important APIs/Data Structures
Uses `UEI_DEFINE(uei)`, `select_cpu_dispatch_dbl_dsp_select_cpu`, exit callback, and struct_ops object.

## Control Flow
`select_cpu` calls `scx_bpf_dsq_insert()` twice for the same task to the global DSQ, intentionally violating dispatch rules. Exit records UEI.

## Dependencies
Depends on sched_ext double-dispatch validation and UEI.

## Integration Points
Paired with `select_cpu_dispatch_dbl_dsp.c`, which expects error exit.

## Risks
The invalid path must execute under workload; otherwise the error may not be observed.

## Test/Build Signals
Pass for the pair is `SCX_EXIT_ERROR`.
