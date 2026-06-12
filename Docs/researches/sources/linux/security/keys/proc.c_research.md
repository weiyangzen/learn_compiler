# Research: sources/linux/security/keys/proc.c

## Purpose

This file implements `/proc/keys` and `/proc/key-users`, exposing key database and per-user quota information through seq_file iterators while filtering output by user namespace mapping and key view permission.

## Important APIs/Data Structures

- `proc_keys_ops` iterates `key_serial_tree` and formats visible keys.
- `proc_key_users_ops` iterates `key_user_tree` and formats quota records.
- `key_proc_init()` creates the proc entries at init time.
- `proc_keys_show()` formats serial, state flags, usage, timeout, permission mask, UID/GID, type name, and type-specific description.
- `proc_key_users_show()` formats per-UID usage/refcount and quota counters.

## Control Flow

`/proc/keys` starts by locking `key_serial_lock`, finding the first key with serial at or above the seq position and a UID visible in the reader's user namespace, and advancing through the serial rb-tree. For each key, `proc_keys_show()` determines whether the reader possesses the key by searching the reader credential keyrings when possessor view bits matter, checks `KEY_NEED_VIEW`, computes an expiry string, reads flags/state, and calls the key type `.describe` method.

`/proc/key-users` locks `key_user_lock`, starts at the first mapped UID in `key_user_tree`, advances through mapped records, and prints usage plus quota totals relative to root or non-root limits.

## Dependencies

The file depends on procfs, seq_file, key serial and user rb-trees, permission checks, process keyring search, user namespace UID/GID mapping, key type describe hooks, key quota globals, and real-time expiry calculation.

## Integration Points

The proc views report state maintained by `key.c`, `process_keys.c`, `keyring.c`, and `gc.c`. Key type-specific descriptions come from registered key types such as keyring and encrypted/user keys. Permission filtering uses the same possession and LSM-aware checks as operational keyctl paths.

## Risks

Iteration holds spinlocks while walking shared rb-trees, so show paths must avoid sleeping while the lock is held beyond the intended seq protocol. Visibility is intentionally filtered by both namespace UID mapping and view permission; mistakes could leak key existence or metadata. State may change concurrently, so fields are read with snapshots and references are not taken for every displayed key.

## Test/Build Signals

Boot should create both proc entries or panic if creation fails. Runtime signals include `/proc/keys` hiding keys without view permission, showing possessor-derived visibility, displaying expired/revoked/negative/invalidated flags correctly, and `/proc/key-users` showing quota changes after adding/removing keys. Namespace tests should confirm unmapped UIDs are hidden.
