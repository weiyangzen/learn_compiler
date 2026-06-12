# Research: sources/linux/tools/testing/selftests/timers/mqueue-lat.c

## Purpose
Measures POSIX message queue timeout latency using absolute timed receive semantics.

## Important APIs/Data Structures
Defines `TARGET_TIMEOUT`, `UNRESONABLE_LATENCY`, `timespec_sub`, `timespec_add`, `mqueue_lat_test`, and main; uses `mq_open`, `mq_timedreceive`, and realtime clocks.

## Control Flow
The test creates a message queue, computes a future timeout, waits for receive timeout, measures actual elapsed time, and fails if latency exceeds the threshold.

## Dependencies
Depends on POSIX message queues, realtime library, filesystem support for mqueue, and scheduler latency within threshold.

## Integration Points
Timer suite latency test for timeout paths outside direct sleep/timer APIs.

## Risks
System load can cause false latency failures. POSIX mqueue limits or missing mount/configuration may prevent setup.

## Test/Build Signals
Build via timers Makefile with `-lrt`. Runtime emits kselftest pass/fail based on timeout latency.
