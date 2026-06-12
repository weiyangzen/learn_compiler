# Research: sources/gcc/libvtv/testsuite/libvtv.mt.cc/register_set_pair_mt.cc

## Purpose
This testcase is the multi-threaded duplicate-insertion sibling of `register_set_pair_inserts_mt.cc`. It keeps the same wave/barrier structure but uses fewer maps and many repeats, so contention is dominated by repeated insertions into already-known sets.

## Important APIs/Data Structures
- Important constants are `NUM_MAPS 200`, `NUM_REPEATS 10`, and `NUM_THREADS 9`.
- Shared coordination state and runtime APIs match the insertion-heavy sibling.

## Control Flow
Each thread waits for the global wave, flips permissions to writable, performs one `RegisterPair` plus one `RegisterSet` for the current map, restores read-only protections, and participates in the CAS-based barrier that advances to the next wave only when all threads finish.

## Dependencies
It depends on `pthread`, GCC atomic builtins, and the VTV runtime API.

## Integration Points
Compared with the inserts-heavy variant, this file leans more on idempotence, duplicate handling, and concurrent permission toggling across many repeats.

## Risks
- Like the sibling file, it shares one global `key_buffer` across threads and uses busy-waiting, so some failures may reflect deliberately aggressive test conditions rather than supported API usage.

## Test/Build Signals
The signal is successful completion of all repeated waves without deadlock or permission-state corruption.
