# Research: sources/linux/tools/testing/selftests/sched_ext/ddsp_bogus_dsq_fail.bpf.c

## Purpose
Negative sched_ext BPF scheduler that attempts direct vtime dispatch to an invalid DSQ id to verify graceful failure.

## Important APIs/Data Structures
Uses `UEI_DEFINE(uei)`, `ddsp_bogus_dsq_fail_select_cpu`, `ddsp_bogus_dsq_fail_exit`, and `ddsp_bogus_dsq_fail_ops`.

## Control Flow
`select_cpu` picks an idle CPU and, when one is available, calls `scx_bpf_dsq_insert_vtime()` with bogus DSQ id `0xcafef00d`. Exit records UEI so userspace can confirm the error path.

## Dependencies
Depends on `scx/common.bpf.h`, idle CPU selection, vtime DSQ insert semantics, and UEI reporting.

## Integration Points
Paired with `ddsp_bogus_dsq_fail.c`, which expects `SCX_EXIT_ERROR` after attach.

## Risks
If no idle CPU path executes during the observation window, the intended failure may not trigger. The hard-coded bogus id must remain invalid.

## Test/Build Signals
Runtime pass for the pair is a scheduler error exit, not a clean scheduler exit.
