# Research: sources/linux/drivers/md/raid5.h

## Purpose
This header defines the internal RAID4/5/6 stripe-cache contract used by the md RAID5 personality. It documents stripe buffer state transitions, declares the major per-stripe and per-array data structures, defines layout algorithm constants, and exposes a small set of helpers implemented by the RAID5 core and journal code.

## Important APIs/Data Structures
`struct stripe_head` is the central cached stripe object: it carries hash/list links, sector and parity indexes, state flags, refcounting, per-device `struct r5dev` entries, async operation state, batching, log/PPL fields, and variable page geometry support. `struct stripe_head_state` is a transient summary used by stripe handling to track reads, writes, failures, computation, logging, and bad-block handling.

`struct r5conf` is the array-level runtime configuration, including stripe hash tables, active/inactive queues, reshape state, worker groups, journal state, per-CPU scratch data, pending bio batching, and cache sizing controls. `enum r5dev_flags`, stripe state bits, operation request bits, `enum check_states`, and `enum reconstruct_states` encode the internal state machine. Exported declarations include `raid5_set_cache_size`, `raid5_compute_blocknr`, `raid5_release_stripe`, `raid5_compute_sector`, `raid5_get_active_stripe`, `raid5_calc_degraded`, and `r5c_journal_mode_set`.

## Control Flow
The file’s opening comments describe the intended flow: bios attach to per-device read/write/written lists, stripes move among hash, inactive, delayed, hold, and handle lists, and `handle_stripe()` schedules async operations while preserving dependencies among parity checks, block computation, parity reconstruction, and I/O. `raid5_get_active_stripe()` acquires or creates active stripe references; `raid5_release_stripe()` returns zero-refcount stripes to handle or inactive queues depending on `STRIPE_HANDLE`.

## Dependencies
The header depends on md core types such as `struct mddev` and `struct md_rdev`, Linux block primitives such as `struct bio`, list/hash/atomic/spinlock infrastructure, `async_tx`-style parity support via `<linux/raid/xor.h>`, DMA engine support, local locks, mempools, shrinkers, and journal/PPL structures referenced by pointer.

## Integration Points
`raid5.c`, `raid5-cache.c`, `raid5-ppl.c`, and md reshape/recovery paths use these definitions to share stripe geometry and state. The algorithm constants map md layout values to RAID5, RAID6, RAID4-like parity placement, and DDF layouts. The cache and journal fields integrate with bitmap flushing, write-back/write-through caching, PPL, and resync/reshape processing.

## Risks
The locking and state comments are part of the contract: changing flag transitions or list/refcount rules can cause use-after-free, lost writes, parity corruption, or deadlocks. Several fields are asynchronously visible, including `disk_info.rdev`, requiring the documented mutex, recovery, or RCU access patterns. Variable stripe sizes under `PAGE_SIZE != DEFAULT_STRIPE_SIZE` add page-offset complexity, and layout validation must remain compatible with on-disk md metadata.

## Test/Build Signals
Build coverage comes from md RAID5/RAID6 configurations that include this header through the RAID5 implementation. Useful runtime signals are successful array creation, reshape, degraded recovery, journal mode switching, cache-size tuning, and parity-check/repair behavior. Static signals include no compiler errors in RAID5 users and no layout regressions in algorithms accepted by `algorithm_valid_raid5()` and `algorithm_valid_raid6()`.
