# Research: sources/linux/security/keys/key.c

## Purpose

This file implements the core key object lifecycle: user quota records, serial-number allocation, key allocation, payload quota reservation, positive and negative instantiation, reference release, serial lookup, key type registration, create-or-update logic, explicit update, revoke, invalidate, generic instantiation, and subsystem initialization.

## Important APIs/Data Structures

- Global trees `key_serial_tree` and `key_user_tree` index keys by serial and quota records by UID.
- `key_jar` is the slab cache for `struct key`.
- `key_types_list` and `key_types_sem` manage registered key types.
- `key_construction_mutex` serializes instantiation and link publication.
- Public exports include `key_alloc()`, `key_payload_reserve()`, `key_instantiate_and_link()`, `key_reject_and_link()`, `key_put()`, `key_lookup()`, `key_create_or_update()`, `key_create()`, `key_update()`, `key_revoke()`, `key_invalidate()`, `generic_key_instantiate()`, `register_key_type()`, and `unregister_key_type()`.

## Control Flow

Allocation validates the description, vets it through the key type when needed, reserves quota, allocates a key object and description, assigns ownership and flags, calls the LSM allocation hook, increments the domain tag, and publishes a random positive serial in `key_serial_tree`. Instantiation preparses payload data if the type supports it, prepares a keyring link edit if a destination is supplied, checks restrictions, and calls the type `.instantiate` method under `key_construction_mutex`. Negative instantiation stores a negative state and expiry instead.

Create-or-update first resolves the key type, preparses the payload, locks the destination keyring, checks restrictions and write permission, optionally finds and updates an existing key, or allocates and instantiates a new key. Revocation marks the key revoked, invokes the type revoke hook, and schedules delayed GC. Invalidation marks the key invalidated and schedules immediate link cleanup. Type unregister removes the type from the registry and asks GC to reap or retype live keys.

## Dependencies

The file depends on keyring internals for index-key hashing, link begin/end/apply, restrictions, and update lookup. It uses LSM hooks for allocation and post-create/update events, kernel random serial generation, workqueue GC scheduling, refcounts, semaphores, RCU payload assignment through helper macros, and quota limits declared here and in `internal.h`.

## Integration Points

`keyctl.c`, `request_key.c`, `keyring.c`, encrypted keys, and other key types use these exported lifecycle APIs. `process_keys.c` initializes root user keyrings after `key_init()` seeds built-in types. `gc.c` consumes final-release state from `key_put()` and key type unregister state from `unregister_key_type()`.

## Risks

Quota accounting spans multiple error paths and must remain balanced on allocation, payload resize, chown, link quota, and final put. Instantiation state publication uses release ordering, so readers rely on correct memory barriers through `mark_key_instantiated()`. Link edits must always be ended to release keyring locks and cancel preallocation on failure. Updating negative keys positively changes state, so callers must account for state transitions and notifications. Random serial allocation must avoid collisions without exposing negative or special serial IDs.

## Test/Build Signals

Signals include successful boot-time `key_init()`, built-in key type presence, add/update/revoke/invalidate keyctl tests, quota exhaustion tests, duplicate create versus update behavior, negative key instantiation and expiry, key type register/unregister tests, and lockdep coverage for instantiate/link paths. LSM-enabled builds should verify hooks can deny allocation or operations cleanly.
