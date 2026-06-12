# Research: sources/linux/security/keys/gc.c

## Purpose

This file implements garbage collection for the key subsystem. It schedules delayed cleanup after expiry or revocation, reaps unreferenced keys from the global serial tree, removes dead links from keyrings, and handles the multi-pass cleanup needed when a key type is unregistered.

## Important APIs/Data Structures

- `key_gc_work` runs `key_garbage_collector()` in process context.
- `key_gc_timer` and `key_gc_next_run` defer link cleanup until expiration/revocation grace periods elapse.
- `key_type_dead` marks keys whose original type was unregistered before all references disappeared.
- `key_gc_flags` encodes expired-link collection and key-type reaping state.
- `key_schedule_gc()`, `key_set_expiry()`, `key_schedule_gc_links()`, and `key_gc_keytype()` are the public internal scheduling entry points.

## Control Flow

Callers schedule immediate or delayed GC through `key_schedule_gc()` or force link scanning with `key_schedule_gc_links()`. The timer callback resets the next-run marker and schedules the work item. The worker scans `key_serial_tree` under `key_serial_lock`, dropping the lock when it needs to run slower operations such as keyring GC, restriction cleanup, RCU synchronization, or key destruction.

For ordinary cleanup, final `key_put()` clears `KEY_FLAG_USER_ALIVE` and schedules GC; the worker removes that key from the serial tree and later frees it from a graveyard list. For key type unregister, `key_gc_keytype()` starts a three-cycle process: mark keys dead, reap keyring links and restrictions to that type, then destroy or retype lingering referenced keys.

## Dependencies

GC depends on `key_serial_tree`, key flags, refcounts, `key_user` quota accounting, RCU grace periods, keyring cleanup helpers, LSM release hooks, and optional key notification watch-list teardown. It also uses each key type's `.destroy` operation to release payload-specific resources.

## Integration Points

`key_put()` schedules GC for unreferenced keys. `key_revoke()`, `key_set_timeout()`, and negative key instantiation schedule delayed expiry cleanup. `unregister_key_type()` invokes `key_gc_keytype()` while holding the key type semaphore. `keyring_gc()` and `keyring_restriction_gc()` in `keyring.c` perform container-specific cleanup when the worker finds keyrings.

## Risks

The worker must balance serial-tree locking with operations that may sleep; incorrect lock retention would deadlock. Reaping key types is deliberately multi-pass because keyrings and RCU readers may still hold references to keys of the unregistering type. Expiry calculations add `key_gc_delay` for non-instant-reap types, so off-by-one or missed scheduling would leave dead links around longer than intended. Payload destruction must occur only once even when keys are retyped to `.dead`.

## Test/Build Signals

Useful signals include key expiry via `keyctl_set_timeout`, revocation/invalidation link cleanup, final key destruction after reference drops, and unregistering a key type with live keys and restricted keyrings. A build should include workqueue, timer, RCU, security, and optional notification code paths. Runtime `/proc/keys` should stop showing inaccessible or dead keys after GC completes.
