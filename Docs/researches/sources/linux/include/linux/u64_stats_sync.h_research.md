# Research: sources/linux/include/linux/u64_stats_sync.h

## Purpose
This header provides helpers for safely updating and reading 64-bit statistics on architectures where naturally atomic 64-bit access is not guaranteed.

## Important APIs/data structures
- `struct u64_stats_sync` contains a sequence counter on 32-bit SMP-style configurations and is empty where no synchronization is needed.
- `u64_stats_t` abstracts the stored counter type, using `local64_t` where needed.
- Counter helpers read, set, add, subtract, increment, and copy arrays of 64-bit statistics.
- Synchronization helpers include `u64_stats_update_begin/end()`, IRQ-safe update variants, `u64_stats_fetch_begin()`, `u64_stats_fetch_retry()`, and IRQ-safe fetch variants.

## Control flow
Writers bracket multi-word statistic updates with update-begin/end, optionally saving IRQ state. Readers snapshot the sequence value, copy one or more counters, and retry if the sequence changed during the read.

## Dependencies
The header includes seqlock, local64, and string helpers, and adapts implementation details based on architecture word size and synchronization requirements.

## Integration points
It integrates network statistics, per-CPU counters, driver statistics, and any fast path that exposes 64-bit counters to readers on 32-bit systems.

## Risks
Readers must use the retry loop correctly or can observe torn counters. Writers must bracket all related updates. IRQ-safe variants are required when updates can occur from interrupt context.

## Test/build signals
Signals include 32-bit and 64-bit builds, lockdep/seqlock cleanliness, statistic readers that retry correctly under concurrent updates, and no torn values in stress tests.
