# Research: sources/linux/tools/testing/selftests/kvm/dirty_log_perf_test.c

## Purpose
This selftest measures dirty logging performance for KVM memstress workloads. It records VM population time, dirty logging enable/disable time, guest dirtying time, dirty-log retrieval time, and optional manual clear time.

## Important APIs/Data Structures
- `struct test_params` controls iterations, physical offset, memory partitioning, backing source, memslot count, write percentage, and random access.
- Global `iteration`, `host_quit`, and `vcpu_last_completed_iteration[]` coordinate host and vCPU worker loops.
- `dirty_log_manual_caps` stores supported `KVM_CAP_MANUAL_DIRTY_LOG_PROTECT2` flags.

## Control Flow
`main()` parses workload shape options, dirty-log mode flags, nested mode, CPU pinning, write percentage, memslots, and backing source. `run_test()` creates a memstress VM, allocates dirty bitmaps, optionally enables manual dirty-log protection, populates memory with 100% writes, enables dirty logging, then loops for the requested iterations. Each iteration releases vCPUs by incrementing `iteration`, waits for all vCPUs to finish, gets dirty logs, and optionally clears them. It then optionally keeps vCPUs running while disabling dirty logging, stops workers, prints averages, and destroys the VM.

## Dependencies
The file depends on `memstress.h`, `guest_modes.h`, KVM capability helpers, Linux bitmap helpers, pthreads, and timing utilities from `test_util.h`.

## Integration Points
Dirty logging integration is through `memstress_enable_dirty_logging()`, `memstress_get_dirty_log()`, `memstress_clear_dirty_log()`, and `memstress_disable_dirty_logging()`. Manual protection is enabled through `KVM_CAP_MANUAL_DIRTY_LOG_PROTECT2`.

## Risks
The test is performance-sensitive and busy-waits on iteration state, so CPU placement affects results. Population uses 100% writes to avoid copy-on-write pollution; changing that would make measurements less meaningful. Running vCPUs during dirty logging disable is opt-in because it can substantially increase runtime.

## Test/Build Signals
The test requires at least two iterations. Success is completion across selected guest modes with timing output. Failure signals are assertion failures for vCPU exits, invalid command-line values, or capability/setup errors.
