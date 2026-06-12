# Research: sources/linux/tools/testing/selftests/sched_ext/maximal.c

## Purpose
User-space harness that verifies the maximal sched_ext scheduler can load and attach.

## Important APIs/Data Structures
Uses generated `maximal` skeleton, `maximal__open/load/destroy()`, struct_ops attach, sleep, and `struct scx_test`.

## Control Flow
Setup opens and loads the skeleton. Run attaches `maximal_ops`, sleeps briefly to let callbacks execute, destroys the link, and returns pass. Cleanup destroys the skeleton.

## Dependencies
Depends on libbpf, generated maximal skeleton, and sched_ext runner headers.

## Integration Points
Registered as `maximal`; also indirectly supports `reload_loop.c` through the same generated scheduler.

## Risks
A short run cannot validate every callback semantically; it mostly catches load, attach, verifier, and gross runtime failures.

## Test/Build Signals
Pass is successful attach/detach without scheduler error or process failure.
