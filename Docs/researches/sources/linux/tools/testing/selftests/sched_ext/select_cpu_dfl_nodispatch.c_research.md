# Research: sources/linux/tools/testing/selftests/sched_ext/select_cpu_dfl_nodispatch.c

## Purpose
Harness for default select_cpu no-dispatch behavior.

## Important APIs/Data Structures
Uses generated `select_cpu_dfl_nodispatch` skeleton, fork/wait workload, BSS `saw_local`, struct_ops attach, and `struct scx_test`.

## Control Flow
Setup loads the skeleton. Run attaches the scheduler, forks children, waits for zero exit statuses, asserts `saw_local` is true, destroys the link, and returns pass. Cleanup destroys the skeleton.

## Dependencies
Depends on libbpf, generated skeleton, fork/wait, and sched_ext runner utilities.

## Integration Points
Registered as `select_cpu_dfl_nodispatch`.

## Risks
The assertion depends on workload and CPU-idle conditions causing a local path. Constrained systems may reduce this behavior.

## Test/Build Signals
Pass is clean child exits and `saw_local` true.
