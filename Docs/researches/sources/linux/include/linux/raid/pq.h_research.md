# Research: sources/linux/include/linux/raid/pq.h

## Purpose
This header defines RAID6 P/Q syndrome generation and recovery interfaces, including kernel and user-space test harness compatibility definitions.

## Important APIs/data structures
`raid6_get_zero_page()` returns a zero page appropriate for kernel or user-space testing. `struct raid6_calls` describes syndrome-generation implementations with `gen_syndrome`, `xor_syndrome`, `valid`, `name`, and `priority`. `struct raid6_recov_calls` describes recovery implementations for two-data and data-plus-P failures. The header declares selected algorithms, architecture-specific candidates, algorithm arrays, `raid6_select_algo()`, Galois-field tables, recovery function pointers, and `raid6_dual_recov()`. `RAID6_OK`, `RAID6_P_BAD`, `RAID6_Q_BAD`, and `RAID6_PQ_BAD` encode syndrome check results.

## Control flow
At initialization or benchmarking time, the RAID6 code scans algorithm descriptors, calls `valid()`, and selects the best routine by priority/performance. Runtime RAID6 write paths call the selected syndrome routines, and recovery paths call selected data reconstruction functions.

## Dependencies
In-kernel builds include block and memory headers and use `ZERO_PAGE`. User-space builds substitute libc types, mmap allocation, timing, printk aliases, config stubs, and feature stubs for standalone algorithm testing.

## Integration points
The MD RAID6 implementation uses this header for parity generation, verification, and recovery. Architecture-specific optimized routines register through the declared `raid6_calls` and `raid6_recov_calls` objects.

## Risks
Algorithm selection must not pick an implementation unsupported by the CPU. The user-space compatibility path must stay aligned with kernel types and page sizing or tests may not reflect kernel behavior. Galois table alignment is performance-sensitive.

## Test/build signals
Signals include kernel RAID6 builds across architectures, user-space RAID6 test/benchmark builds, algorithm selection output, parity verification return codes, and recovery tests for P, Q, and dual-disk failures.
