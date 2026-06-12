# Research: sources/gcc/libvtv/testsuite/libvtv.mt.cc/register_set_pair_inserts_mt.cc

## Purpose
This testcase is the multi-threaded, insertion-heavy stress test for the VTV registration APIs. It coordinates several threads so they all perform the same map insertion wave before advancing, maximizing concurrent pressure on permission changes and set updates.

## Important APIs/Data Structures
- Important constants are `NUM_THREADS 9`, `NUM_MAPS 2000`, and `NUM_REPEATS 1`.
- Key shared state is `volatile maps[]`, `current_map`, and `threads_completed_it`.
- The runtime APIs under test are `__VLTChangePermission`, `__VLTRegisterPair`, and `__VLTRegisterSet`.

## Control Flow
Each worker spins until `current_map` permits the next wave, flips the runtime to read/write, registers one fake vtable and a fake set for the current map, restores read-only protections, and then uses a compare-and-swap barrier to advance the global wave only after every thread has completed that iteration.

## Dependencies
It depends on `pthread`, GCC atomic builtins, the VTV runtime headers, and the same synthetic key encoding used by the single-threaded registration tests.

## Integration Points
The file specifically exercises the runtime's documented concurrency limits and its lock around permission changes, rather than only the hash set logic.

## Risks
- Threads all write through a single global `key_buffer`, so the testcase is intentionally racy and stress-oriented; it is probing robustness under harsh conditions rather than modeling ideal API use.
- Busy-wait synchronization makes it sensitive to scheduler behavior.

## Test/Build Signals
The intended signal is that all waves complete and print progress without deadlock, permission faults, or runtime assertions.
