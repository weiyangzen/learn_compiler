# Research: sources/gcc/libitm/method-ml.cc

## Purpose
Implements libitm's multi-lock write-through backend, the main scalable STM path for multi-threaded workloads.

## Important APIs/Data Structures
Defines method group `ml_mg` with global time, a large orec array, incarnation bits, overflow handling, and `orec_iterator` hashing memory stripes to orecs. `ml_wt_dispatch` provides pre-read/pre-write validation, snapshot extension, commit-time timestamping, rollback-time incarnation advancement, and support checks.

## Control Flow
Reads map an address range to orecs, capture orec values into the read log, load data, then post-validate. Writes acquire each covering orec, log prior values in both write and undo logs, and write through. Commit gets a global commit time, validates if needed, releases orecs with that time, and publishes a privatization barrier time.

## Dependencies
Depends on `libitm_i.h`, read/write/undo logs in `gtm_thread`, atomics, and dispatch macros.

## Integration Points
Chosen by `retry.cc` as the default multi-thread fallback when HTM is unavailable. `priv-1.c` explicitly forces `ml_wt` because this backend must enforce privatization safety correctly.

## Risks
This is the most complex backend here: overflow, incarnation reuse, snapshot extension, and memory-order rules are all subtle. Comments explicitly note nonatomic load/store compromises.

## Test/Build Signals
`priv-1.c` is the clearest backend-specific test signal. General concurrent correctness is also exercised by `simple-2.c` and reentrant/cancel tests.
