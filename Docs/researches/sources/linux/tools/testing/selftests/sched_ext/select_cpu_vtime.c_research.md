# Research: sources/linux/tools/testing/selftests/sched_ext/select_cpu_vtime.c

## Purpose
Harness for direct vtime dispatch from `select_cpu`.

## Important APIs/Data Structures
Uses generated `select_cpu_vtime` skeleton, BSS `consumed`, struct_ops attach, sleep, and `struct scx_test`.

## Control Flow
Setup loads the skeleton. Run asserts `consumed` starts false, attaches the scheduler, sleeps one second, asserts `consumed` became true, destroys the link, and returns pass. Cleanup destroys the skeleton.

## Dependencies
Depends on libbpf, generated skeleton, and sched_ext runner helpers.

## Integration Points
Registered as `select_cpu_vtime`.

## Risks
The one-second window assumes at least one dispatched task reaches the vtime DSQ.

## Test/Build Signals
Pass is `consumed` toggling true after attach.
