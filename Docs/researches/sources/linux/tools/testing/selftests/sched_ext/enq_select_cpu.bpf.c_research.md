# Research: sources/linux/tools/testing/selftests/sched_ext/enq_select_cpu.bpf.c

## Purpose
Implements a scheduler that exercises `scx_bpf_select_cpu_dfl()` from enqueue context and from a syscall BPF program.

## Important APIs/Data Structures
Defines `UEI_DEFINE(uei)`, `enq_select_cpu_select_cpu`, `enq_select_cpu_enqueue`, `enq_select_cpu_exit`, and syscall program `select_cpu_from_user()` with `struct task_cpu_arg`.

## Control Flow
`select_cpu` returns the previous CPU without dispatching so tasks reach enqueue. `enqueue` calls default CPU selection, dispatching locally on a found CPU or globally otherwise. The syscall program looks up a task by pid and calls the same default selection helper. Exit records UEI.

## Dependencies
Depends on sched_ext default CPU selection kfuncs, task lookup/release, DSQ insert helpers, and UEI support.

## Integration Points
Paired with `enq_select_cpu.c`, which attaches the scheduler and invokes the syscall program via `bpf_prog_test_run_opts()`.

## Risks
Default CPU selection results depend on idle state and task cpumasks. User-task lookup must be released correctly to satisfy verifier/lifetime rules.

## Test/Build Signals
Pass requires clean UEI exit and successful syscall BPF program execution.
