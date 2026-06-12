# Research: sources/gcc/libitm/config/linux/rwlock.cc

## Purpose
Implements libitm’s Linux-specific blocking reader-writer lock using futexes and Dekker-style synchronization. This lock mediates mutual exclusion between active transactions and serial/irrevocable execution, making it central to correctness under contention.

## Important APIs/Data Structures
Defines `gtm_rwlock::read_lock`, `read_unlock`, `write_lock_generic`, `write_lock`, `write_upgrade`, `write_upgrade_finish`, and `write_unlock`. The logic revolves around atomic fields in `gtm_rwlock`: `writers`, `writer_readers`, `readers`, and the per-thread `shared_state` field stored in each `gtm_thread`.

## Control Flow
Readers take a fast path by publishing read intent in `shared_state`, fencing, and checking whether a writer exists; otherwise they clear intent and enter a futex-based slow path. Writers acquire or contend on the `writers` futex word, fence, scan `gtm_thread::list_of_threads` for active readers, optionally cooperate with upgrade logic via `snapshot_most_recent()`, and then wake blocked peers through `writer_readers` or `readers` when unlocking.

## Dependencies
Includes `libitm_i.h`, `futex.h`, and `<limits.h>`. It depends on `gtm_thread::list_of_threads`, dispatch functionality exposed by `abi_disp()`, and the futex wrappers in `config/linux/futex.cc`.

## Integration Points
This file supplies the Linux implementation of `gtm_rwlock` declared in `config/linux/rwlock.h` and used by `beginend.cc` as `gtm_thread::serial_lock`. It is therefore directly on the transaction begin/commit/abort synchronization path.

## Risks
The code intentionally uses delicate memory-ordering and lost-wakeup avoidance patterns; regressions are likely to manifest as rare hangs, unfairness, or privatization-safety violations rather than obvious crashes. Upgrade handling is also intentionally best-effort and can fail under writer competition, which is correct but easy to misread as a bug.

## Test/Build Signals
High-value tests are multi-threaded contention scenarios with reader/writer races, upgrades, aborts, and privatization patterns. Runtime deadlocks or missed wake-ups are the strongest failure signal; build errors usually indicate mismatches with the lock layout or futex layer.
