# Research: sources/linux/tools/testing/selftests/sched_ext/minimal.c

## Purpose
User-space harness for validating that the minimal sched_ext scheduler can load and attach.

## Important APIs/Data Structures
Uses generated `minimal` skeleton, struct_ops attach, and `struct scx_test` registration.

## Control Flow
Setup opens and loads the skeleton. Run attaches `minimal_ops`, sleeps briefly, destroys the link, and returns pass. Cleanup destroys the skeleton.

## Dependencies
Depends on libbpf, generated skeleton, and sched_ext runner helpers.

## Integration Points
Registered as `minimal` and also provides the skeleton used by `total_bw.c`.

## Risks
Short attach duration provides limited runtime coverage beyond registration and default operations.

## Test/Build Signals
Pass is successful load, attach, short run, and link destroy.
