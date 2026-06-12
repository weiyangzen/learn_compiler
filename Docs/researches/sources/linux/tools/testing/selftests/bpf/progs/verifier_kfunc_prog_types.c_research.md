# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_kfunc_prog_types.c

## Purpose
This file validates that selected kfunc families are available across raw tracepoint, syscall, tracepoint, and perf_event program types. It covers task, cgroup, and cpumask acquisition/release flows.

## Important APIs/Data Structures
Helper routines call `bpf_get_current_task_btf`, `bpf_task_from_pid`, `bpf_task_acquire/release`, `bpf_cgroup_from_id`, `bpf_cgroup_acquire/release`, `bpf_cpumask_create/acquire/set_cpu/test_cpu/release`, and shared declarations from `cgrp_kfunc_common.h`, `cpumask_common.h`, and `task_kfunc_common.h`.

## Control Flow
Three static load-test routines exercise one kfunc family each and correctly release acquired references. Four program types call each routine through `BPF_PROG` wrappers, producing a matrix of accepted loads.

## Dependencies
It depends on kfunc registration for task, cgroup, and cpumask APIs, BTF type metadata, and reference tracking. It also needs the relevant helper headers and GPL license for kfunc access.

## Integration Points
The selftest harness expects all matrix entries to load successfully. The file integrates with program-type kfunc allow lists and reference lifecycle validation.

## Risks
Program-type kfunc allow-list changes or reference ownership changes can break this matrix. Missing kernel config or test kfunc declarations can also prevent build or load.

## Test/Build Signals
All twelve programs should verify successfully. Reference leaks or invalid releases would be caught at load time by the verifier.
