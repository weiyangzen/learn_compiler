# Research: sources/linux/tools/testing/selftests/sched_ext/create_dsq.bpf.c

## Purpose
Implements a sched_ext BPF scheduler that stress-tests dispatch queue creation and destruction during scheduler init and per-task lifecycle callbacks.

## Important APIs/Data Structures
Callbacks are `create_dsq_init_task`, `create_dsq_exit_task`, and `create_dsq_init`; scheduler object is `create_dsq_ops`.

## Control Flow
For each task entering the scheduler, `init_task` creates a DSQ named by pid; `exit_task` destroys that DSQ. Scheduler init creates and destroys DSQs in a fixed loop to validate repeated operations before registration completes.

## Dependencies
Depends on `scx/common.bpf.h` and kfuncs `scx_bpf_create_dsq()` and `scx_bpf_destroy_dsq()`.

## Integration Points
Paired with `create_dsq.c`, which simply loads and attaches the struct_ops scheduler to validate these callbacks succeed.

## Risks
PID-based DSQ ids can collide with other conventions if reused outside this isolated test. Any create failure calls `scx_bpf_error()` and terminates the scheduler.

## Test/Build Signals
Build requires sched_ext DSQ kfuncs. Runtime pass is successful attach/detach without scheduler error.
