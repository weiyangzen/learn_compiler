# Research: sources/linux/tools/testing/selftests/sched_ext/select_cpu_dispatch.bpf.c

## Purpose
Implements direct dispatch from `ops.select_cpu()` to built-in local or global DSQs.

## Important APIs/Data Structures
Defines `select_cpu_dispatch_select_cpu` and struct_ops `select_cpu_dispatch_ops`.

## Control Flow
`select_cpu` tries to use the previous CPU if idle, otherwise picks an idle CPU from the task cpumask, dispatching locally when possible and globally otherwise, then returns the selected CPU.

## Dependencies
Depends on `scx_bpf_test_and_clear_cpu_idle()`, `scx_bpf_pick_idle_cpu()`, and DSQ insert helpers.

## Integration Points
Paired with `select_cpu_dispatch.c`, which forks workloads under the scheduler and expects no errors.

## Risks
Direct dispatch paths are sensitive to idle CPU state and task cpumasks. Incorrect double dispatch or invalid DSQ would be caught by separate negative tests.

## Test/Build Signals
Pass is successful attach/run/detach without scheduler error.
