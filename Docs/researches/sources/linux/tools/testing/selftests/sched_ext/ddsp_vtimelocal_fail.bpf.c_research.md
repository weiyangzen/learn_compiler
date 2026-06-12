# Research: sources/linux/tools/testing/selftests/sched_ext/ddsp_vtimelocal_fail.bpf.c

## Purpose
Negative sched_ext BPF scheduler that attempts vtime dispatch to the built-in local DSQ, which should be rejected.

## Important APIs/Data Structures
Defines `UEI_DEFINE(uei)`, `ddsp_vtimelocal_fail_select_cpu`, `ddsp_vtimelocal_fail_exit`, and struct_ops `ddsp_vtimelocal_fail_ops`.

## Control Flow
`select_cpu` picks an idle CPU and calls `scx_bpf_dsq_insert_vtime()` with `SCX_DSQ_LOCAL`, intentionally violating vtime dispatch rules. Exit records UEI.

## Dependencies
Depends on sched_ext BPF helpers for idle CPU selection, vtime DSQ insert, and UEI recording.

## Integration Points
Paired with `ddsp_vtimelocal_fail.c`, which expects an error exit after scheduler attachment.

## Risks
The invalid path is scheduler-activity dependent. If built-in DSQ validation changes, expected exit behavior must be updated with the kernel contract.

## Test/Build Signals
Runtime pass for the pair is `SCX_EXIT_ERROR`.
