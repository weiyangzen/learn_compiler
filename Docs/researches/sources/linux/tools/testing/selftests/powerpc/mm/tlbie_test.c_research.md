# Research: sources/linux/tools/testing/selftests/powerpc/mm/tlbie_test.c

## Purpose
Stress-tests a PowerPC TLB invalidation (`tlbie`) and PID/context-switch race by combining cache flush/load/compare/store loops with concurrent memory protection snapshots.

## Important APIs/Data Structures
Defines low-level `dcbf()`, error/report helpers, store-pattern encode/decode helpers, CPU binding, signal/alarm handling, and a large `main()` orchestration. Important constants include `MAX_THREADS`, `RIM_CHUNK_SIZE`, thread/word/sweep bit masks, and futex/thread state fields.

## Control Flow
Multiple rim threads repeatedly flush, load, compare, and store encoded patterns in exclusive chunks. A snapshot thread marks memory read-only, copies and restores it, while context-switch activity runs. Any compare corruption signals all threads and exits with diagnostic data.

## Dependencies
Uses pthreads, futex/syscall, shared memory, mmap/mprotect, CPU affinity, signals, timers, prctl, and PowerPC `dcbf` assembly.

## Integration Points
Built as `TEST_GEN_PROGS_EXTENDED` in the mm Makefile, reflecting heavier stress/runtime requirements than ordinary generated programs.

## Risks
Highly timing-sensitive and CPU-topology-sensitive. False negatives are possible if stress is too low; false environment failures can come from affinity, mapping, timer, or permission constraints.

## Test/Build Signals
A clean run with no corruption messages before timeout/completion is the primary signal. Any encoded-pattern mismatch is treated as a serious TLB/context race indicator.
