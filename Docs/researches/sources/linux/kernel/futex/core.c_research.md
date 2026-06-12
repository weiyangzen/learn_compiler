# Research: sources/linux/kernel/futex/core.c

## Purpose
`core.c` provides the shared futex substrate: key derivation from user addresses, global and optional per-mm private hash tables, hash-bucket queue primitives, robust futex cleanup at exec/exit, PI-state exit cleanup, fault-injection support, private-hash prctl operations, and boot-time futex hash initialization.

## Important APIs/Data Structures
- Global hash state is held in `__futex_data`, exposed locally as `futex_hashmask`, `futex_hashshift`, and per-NUMA-node `futex_queues`.
- `struct futex_private_hash` backs optional per-mm private futex hashes, with `state`, `hash_mask`, `mm`, `custom`, RCU linkage, and flexible `queues[]`.
- Core public functions include `get_futex_key()`, `futex_hash()`, `futex_private_hash()`, `futex_hash_get()`, `futex_hash_put()`, `futex_setup_timer()`, `fault_in_user_writeable()`, `futex_top_waiter()`, `futex_q_lock()`, `futex_q_unlock()`, `__futex_queue()`, `futex_unqueue()`, `futex_unqueue_pi()`, `futex_exec_release()`, `futex_exit_release()`, `futex_exit_recursive()`, `futex_mm_init()`, `futex_hash_free()`, `futex_hash_allocate_default()`, and `futex_hash_prctl()`.
- Robust-list helpers include `handle_futex_death()`, `exit_robust_list()`, and compat variants.
- Queue state is represented by `struct futex_q` from `futex.h`; queue ordering uses priority lists under `struct futex_hash_bucket`.

## Control Flow
`futex_init()` allocates one global hash table per NUMA node, initializes each `futex_hash_bucket`, sets the mask and shift, and runs as a `core_initcall`. Runtime operations start with `get_futex_key()`, which validates alignment and access, handles NUMA node metadata, then builds either a private key from `current->mm` plus page-aligned address or a shared key from anonymous/shared-mm state or inode sequence plus page offset.

Queueing paths call `futex_hash()` to select a bucket, increment waiter counts before locking via `futex_q_lock()`, insert with `__futex_queue()`/`futex_queue()`, and remove with `futex_unqueue()` or `futex_unqueue_pi()`. Robust cleanup on exit or exec enters `futex_cleanup_begin()`, walks robust lists to set `FUTEX_OWNER_DIED` and wake waiters, clears PI state via `exit_pi_state_list()`, then publishes `FUTEX_STATE_OK` or `FUTEX_STATE_DEAD`.

When `CONFIG_FUTEX_PRIVATE_HASH` is enabled, fork and prctl paths can allocate per-mm hash tables. Replacement pivots through `mm->futex_phash_new`, RCU grace periods, and a percpu-to-atomic reference transition so active buckets remain valid while rehashing waiters.

## Dependencies
This file depends on user access, GUP/page and folio metadata, inode sequence state, mempolicy and NUMA APIs, RCU, priority lists, debugfs fault injection, hrtimers, task exit state, robust-list UAPI structures, rtmutex internals for PI cleanup, and mm lifetime management.

## Integration Points
- `fork.c` calls `futex_mm_init()`, `futex_hash_free()`, and `futex_hash_allocate_default()`.
- Exit/exec paths outside this file call `futex_exit_release()`, `futex_exec_release()`, or `futex_exit_recursive()`.
- `waitwake.c`, `pi.c`, and `requeue.c` depend on the key, hash, queue, waiter count, and fault helpers here.
- `prctl` dispatch can call `futex_hash_prctl()` for private hash slot control.

## Risks
- `get_futex_key()` is race-heavy around page migration, shmem swapcache transitions, inode lifetime, shared mappings, and COW; false-positive key matches are especially dangerous for PI futexes.
- Waiter count memory barriers in `futex_q_lock()` and `futex_hb_waiters_pending()` are required to avoid lost wakeups.
- Private-hash resizing has complex RCU and reference-count transitions; premature free or incorrect pivoting can corrupt active wait queues.
- Robust-list walking trusts userspace pointers only defensively; malformed lists can prevent cleanup and leave userspace locks wedged.
- Exit PI cleanup must coordinate `hb->lock`, `pi_mutex.wait_lock`, and `task->pi_lock` in the documented order.

## Test/Build Signals
- Build coverage should include `CONFIG_FUTEX`, `CONFIG_FUTEX_PI`, `CONFIG_FUTEX_PRIVATE_HASH`, `CONFIG_FUTEX_MPOL`, `CONFIG_COMPAT`, `CONFIG_FAIL_FUTEX`, MMU and NOMMU variants.
- Runtime signals include futex wait/wake tests, robust mutex owner-death tests, PI futex tests, process exit/exec while holding futexes, private hash prctl tests, NUMA futex tests, and fault-injection paths for `-EFAULT`/retry handling.
