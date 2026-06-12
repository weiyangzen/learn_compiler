# Research: sources/linux/arch/x86/kvm/mmu/tdp_iter.c

## Purpose
`tdp_iter.c` implements the pre-order iterator used to traverse TDP MMU page tables. It provides restartable, level-aware stepping over TDP SPTEs so callers can scan ranges, yield under contention, and safely resume from the root.

## Important APIs/data structures
- `struct tdp_iter` is defined in the companion header and stores traversal state, current level, current GFN, PT path, current SPTE pointer/value, and yield bookkeeping.
- Functions: `tdp_iter_start()`, `tdp_iter_restart()`, `tdp_iter_next()`, and `spte_to_child_pt()`.
- Internal helpers `tdp_iter_refresh_sptep()`, `try_step_down()`, `try_step_side()`, and `try_step_up()` implement traversal mechanics.

## Control flow
- `tdp_iter_start()` validates the root, initializes path state with the root SPT, records the root ASID and GFN mask, then calls `tdp_iter_restart()`.
- `tdp_iter_restart()` resets yield state, rounds the pending target GFN up to the current level, refreshes the SPTE pointer/value, and marks the iterator valid again.
- `tdp_iter_next()` advances in pre-order. It first restarts if the walk previously yielded; otherwise it tries to descend into a present non-leaf child, then moves sideways within a PT page, and if needed walks back up until it can continue sideways or exhausts the tree.
- `spte_to_child_pt()` converts a present non-leaf SPTE into a host virtual pointer for the child PT.

## Dependencies
- Uses SPTE helpers from `spte.h` and internal MMU types from `mmu_internal.h`.
- Assumes RCU-protected TDP page tables and level/GFN helpers such as `gfn_round_for_level()` and `KVM_PAGES_PER_HPAGE()`.

## Integration points
- Consumed heavily by `tdp_mmu.c` range operations such as mapping, zapping, aging, write-protecting, huge-page splitting, and dirty clearing.
- Designed to cooperate with yield/restart logic in TDP walkers that temporarily drop `mmu_lock` and RCU protection.

## Risks
- Iterator correctness is critical: a bad `gfn`/`sptep` refresh could skip or duplicate mappings.
- `spte_to_child_pt()` trusts that present non-leaf SPTE PFNs remain valid under the caller’s RCU/locking contract.
- Yield/restart logic depends on callers respecting `iter->yielded`.

## Test/build signals
- `WARN_ON_ONCE` rejects invalid roots or out-of-range GFN masks at iterator start.
- The traversal algorithm is concise and deterministic, which makes it a natural target for targeted unit reasoning and runtime trace inspection by higher-level callers.
