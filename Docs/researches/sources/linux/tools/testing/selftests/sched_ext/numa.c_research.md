# Research: sources/linux/tools/testing/selftests/sched_ext/numa.c

## Purpose
Harness for the NUMA-aware sched_ext scheduler.

## Important APIs/Data Structures
Uses generated `numa` skeleton, compatibility enum initialization, struct_ops attach, UEI checks, and `struct scx_test`.

## Control Flow
Setup opens the skeleton, initializes enums including `SCX_PICK_IDLE_IN_NODE`, loads the BPF program, and stores the context. Run attaches `numa_ops`, sleeps, checks UEI `SCX_EXIT_NONE`, destroys the link, and returns pass. Cleanup destroys the skeleton.

## Dependencies
Depends on libbpf, generated skeleton, sched_ext compatibility/user headers, and runner utilities.

## Integration Points
Registered as `numa` in the sched_ext runner.

## Risks
Limited NUMA topology may reduce meaningful coverage, though helper paths still run.

## Test/Build Signals
Pass is successful load/attach/detach with no scheduler error.
