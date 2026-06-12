# Research: sources/linux/drivers/net/wireless/ath/dfs_pri_detector.c

## Purpose
`dfs_pri_detector.c` implements pulse repetition interval matching for a single radar pattern type. It maintains pulse and candidate-sequence queues, detects periodic or multi-PRI pulse trains within tolerance, and uses shared singleton pools to reduce allocation churn.

## Important APIs and Data Structures
The exported constructor is `pri_detector_init()`, returning a `struct pri_detector` with `exit`, `add_pulse`, and `reset` function pointers. Internal `struct pulse_elem` stores pulse timestamps. `struct pri_sequence` records candidate sequences. Global `global_dfs_pool_stats`, `pulse_pool`, `pseq_pool`, `singleton_pool_references`, and `pool_lock` track reusable elements and statistics.

## Control Flow
`pri_detector_add_pulse()` filters pulses by width, timestamp spacing, and chirp requirement. It updates existing sequences, creates new sequences from queued pulses whose deltas fit the configured PRI range, checks whether any sequence exceeds the pulse threshold and false-pulse ratio, and queues the pulse only if no detection occurred. Reset returns all pulse and sequence elements to the global pools. Exit resets state, deregisters the pool reference, and frees the detector.

## Dependencies
The file depends on Linux lists, slab allocation, spinlocks, `ath.h`, `dfs_pattern_detector.h`, and `dfs_pri_detector.h`. It uses `GFP_ATOMIC` allocation because pulse processing can happen in atomic contexts.

## Integration Points
`dfs_pattern_detector.c` creates one PRI detector per radar type per channel and calls `add_pulse()` for each incoming pulse. Pool statistics are exposed through the pattern detector interface.

## Risks
Detector correctness depends on tolerance math in `pde_get_multiple()`, sequence window trimming, and false-pulse accounting. Timestamp arithmetic assumes monotonically increasing timestamps except when the higher-level pattern detector resets on wraparound. Global pools are protected by `spin_lock_bh`, but misuse of detector lifetime could corrupt shared pool counters. The source snapshot contains duplicated comments but no obvious semantic issue from those duplicates.

## Test and Build Signals
Tests should cover exact PRI matches, near-tolerance matches, fraction/multiple matching, too-narrow/too-wide pulses, chirp-required patterns, false pulses, queue window expiry, reset/exit pool accounting, and allocation failure. Build with DFS certification support enabled so callers instantiate detectors.
