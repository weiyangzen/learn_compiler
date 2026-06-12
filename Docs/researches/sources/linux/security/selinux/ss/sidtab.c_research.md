# Research: sources/linux/security/selinux/ss/sidtab.c

## Purpose

`sidtab.c` implements the SELinux SID table, a lock-free-read, append-only mapping from numeric SIDs to security contexts plus a reverse context-to-SID hash. It also supports initial SIDs, live policy-reload conversion, freezing old tables, hash diagnostics, and an optional SID-to-string LRU cache.

## Important APIs/Data Structures

- Public functions: `sidtab_init()`, `sidtab_set_initial()`, `sidtab_search_entry()`, `sidtab_search_entry_force()`, `sidtab_context_to_sid()`, `sidtab_convert()`, `sidtab_cancel_convert()`, `sidtab_freeze_begin()`, `sidtab_freeze_end()`, `sidtab_destroy()`, `sidtab_hash_stats()`, and optional `sidtab_sid2str_{put,get}()`.
- Internal lookup tree uses page-sized inner and leaf nodes addressed by SID-derived indexes.
- `context_to_sid` is an RCU hash table for reverse lookup by `context_compute_hash()`.
- `sidtab_convert_params` links an old sidtab to a target sidtab and conversion arguments during policy reload.
- `sidtab_str_cache` stores optional RCU-protected context strings with LRU eviction.

## Control Flow

Initialization clears roots, initial SID slots, conversion state, hash table, locks, and optional cache state. Initial SIDs are copied into fixed `isids[]` slots and inserted into the reverse hash only if the context is not already represented.

Normal lookup reads `count` with acquire semantics and traverses the preallocated tree without locking. `sidtab_context_to_sid()` first tries the RCU reverse hash; on miss it locks, rechecks, rejects frozen tables, allocates the next leaf entry, copies the context, optionally live-converts it into the target sidtab, publishes the new count with release semantics, and adds the entry to the RCU hash.

Policy reload uses `sidtab_convert()` to enable live conversion under the old table lock, copy existing entries into the new table outside the lock, rebuild the target hash while locked, and leave cancellation/commit to services code. Freezing blocks further insertions before RCU publication of a new policy.

## Dependencies

The implementation depends on `context` helpers for copy, destroy, equality, and hashing; `services_convert_context()` for policy reload; SELinux SID constants; Linux RCU hash/list APIs; spinlocks; slab allocation; memory barriers; and optional SID string cache configuration.

## Integration Points

`policydb_load_isids()` initializes and populates initial SID entries. `services.c` uses the sidtab for every SID/context conversion, access decision, object context lazy SID assignment, policy reload conversion, hash stats, and policy teardown. Context string conversion uses the optional sid-to-string cache through `sidtab_entry_to_string()`.

## Risks

The lock-free lookup protocol relies on release/acquire ordering around `count`; publishing count too early exposes uninitialized entries. Reverse-hash entries are embedded in SID entries, so object lifetime must outlive RCU readers. Live conversion must handle contexts added while conversion is running. Frozen tables return `-ESTALE`, and callers must retry against the new policy. Optional cache eviction must not expose freed strings before RCU grace periods.

## Test/Build Signals

Build coverage should include different `CONFIG_SECURITY_SELINUX_SIDTAB_HASH_BITS` and SID-to-string cache enabled/disabled. Runtime signals include successful initial SID lookup, duplicate-context initial SID handling, SID allocation under concurrent readers, policy reload preserving existing SIDs, `-ESTALE` retry behavior, useful hash stats, and no KCSAN/RCU complaints under stress.
