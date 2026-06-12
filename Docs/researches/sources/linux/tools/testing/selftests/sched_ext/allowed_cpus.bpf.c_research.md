# Research: sources/linux/tools/testing/selftests/sched_ext/allowed_cpus.bpf.c

## Purpose
Implements a sched_ext BPF scheduler that validates `scx_bpf_select_cpu_and()` against an allowed cpumask and exposes a syscall BPF program for userspace-directed selection tests.

## Important APIs/Data Structures
Defines `UEI_DEFINE(uei)`, a private `bpf_cpumask` kptr, `validate_idle_cpu()`, struct_ops callbacks `allowed_cpus_select_cpu`, `allowed_cpus_enqueue`, `allowed_cpus_init`, `allowed_cpus_exit`, and syscall program `select_cpu_from_user()` using `struct task_cpu_arg`.

## Control Flow
Init allocates and initializes an allowed cpumask from online CPUs. `select_cpu` and `enqueue` call `scx_bpf_select_cpu_and()`, validate idle/allowed results, insert locally or globally, and kick idle CPUs. The syscall program looks up a task by pid and selects a CPU from the task cpumask. Exit records UEI.

## Dependencies
Depends on `scx/common.bpf.h`, BPF cpumask kfuncs, sched_ext DSQ APIs, task lookup/release helpers, and generated skeleton data maps.

## Integration Points
Paired with `allowed_cpus.c`, which loads the skeleton, attaches `allowed_cpus_ops`, and drives the syscall program with `bpf_prog_test_run_opts()`.

## Risks
Kptr cpumask lifetime and release discipline are critical. Incorrect validation can call `scx_bpf_error()` and force scheduler exit. User-provided task pids must resolve correctly during syscall test runs.

## Test/Build Signals
Build requires sched_ext BPF kfunc availability. Runtime pass requires UEI kind `SCX_EXIT_NONE` after userspace selection and a short attached scheduler run.
