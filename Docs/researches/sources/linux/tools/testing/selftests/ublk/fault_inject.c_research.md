# Research: sources/linux/tools/testing/selftests/ublk/fault_inject.c

## Purpose
This ublk target simulates delayed completions and server death during fetch to test kernel teardown, recovery, and outstanding-I/O handling.

## Important APIs and Data Structures
It defines private `struct fi_opts` with `delay_ns` and `die_during_fetch`. Target ops include `ublk_fault_inject_tgt_init()`, `ublk_fault_inject_pre_fetch_io()`, `ublk_fault_inject_queue_io()`, `ublk_fault_inject_tgt_io_done()`, command-line parsing for `--delay_us` and `--die_during_fetch`, and usage output.

## Control Flow
Initialization creates a 250 GiB virtual device and stores options. Before fetch, the target can submit live commands and `SIGKILL` itself when tag 1 is about to be fetched. Normal I/O queues an io_uring timeout for the configured delay, and completion returns the request byte count after seeing `-ETIME`.

## Dependencies
It depends on liburing timeout operations, ublk target callbacks in `kublk.h`, signals, and ublk basic parameter UAPI.

## Integration Points
It is registered in `kublk.c` as target `fault_inject` and used by generic recovery/teardown shell tests including `test_generic_06.sh` and `test_generic_17.sh`.

## Risks
It intentionally kills the process in one mode. Auto zero-copy fallback is rejected. Delay is stored as nanoseconds but supplied as microseconds, so overflow or large delays can distort runtime.

## Test/Build Signals
Build success registers `fault_inject_tgt_ops`. Runtime success is observed indirectly by shell tests that expect fast I/O error after daemon death or SIGKILL exit code 137 during recovery.
