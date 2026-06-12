# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_spin_lock.c

## Purpose
This file validates verifier rules for `bpf_spin_lock` and `bpf_spin_unlock`. It checks correct locking, forbidden direct access to lock fields, helper calls under lock, missing or mismatched unlocks, subprogram locking, absolute packet loads under lock, state comparison of lock IDs, and bounded-loop usage while locked.

## Important APIs/Data Structures
`struct val` contains an integer counter and `struct bpf_spin_lock l`. `map_spin_lock` is a one-entry array map storing `struct val`. Tests call `bpf_map_lookup_elem`, `bpf_spin_lock`, `bpf_spin_unlock`, `bpf_get_prandom_u32`, and `bpf_ktime_get_ns`; the final C test uses `bpf_for` inside a locked region.

## Control Flow
Most tests look up the map element, derive the lock address at offset `4`, lock it, perform an operation, then unlock or intentionally violate a rule. Failure cases read lock memory directly, call helpers while locked, exit without unlocking, unlock without a lock, double-lock, unlock a different map value, or use `ld_abs` under lock. State-comparison tests create two map-value IDs and branch so the same unlock instruction may correspond to different but consistently mapped IDs. The final C test locks the value, runs a bounded loop, unlocks, and returns.

## Dependencies
The file depends on `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, and `bpf_misc.h`. It depends on verifier support for spin locks in map values, lock-record tracking, state-frequency testing via `BPF_F_TEST_STATE_FREQ`, and unprivileged policy that rejects these tests.

## Integration Points
It integrates with verifier lock-state tracking, map-value pointer identity, helper-call restrictions, and state pruning/regsafe checks. It also tests interaction between lock state and bounded-loop verification in tc programs.

## Risks
Spin-lock verifier behavior is security-sensitive because missed lock state can permit deadlocks, invalid unlocks, or helper calls in atomic sections. Tests that assert log strings like `cannot be accessed directly`, `calls are not allowed`, and `bpf_spin_unlock of different lock` must be updated cautiously if diagnostics change.

## Test/Build Signals
Expected success includes `spin_lock_test1_success`, subprogram lock/unlock pairing, similar-ID mapping log `safe`, and the C bounded-loop-under-lock program. Expected failures include direct lock field access, missing unlock, unlock without lock, double lock, different lock unlock, and `ld_abs` inside a locked region.
