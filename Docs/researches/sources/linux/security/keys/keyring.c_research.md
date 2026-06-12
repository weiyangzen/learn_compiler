# Research: sources/linux/security/keys/keyring.c

## Purpose

This file implements keyrings as a key type and as indexed containers of links to other keys. It handles keyring allocation, naming, lookup, recursive search, link/unlink/move/clear operations, cycle prevention, restrictions, namespace cleanup, and keyring-specific garbage collection.

## Important APIs/Data Structures

- `struct key_type key_type_keyring` defines keyring behavior.
- Keyring contents are stored in `keyring->keys`, an associative array keyed by `struct keyring_index_key`.
- `KEYRING_PTR_SUBTYPE` tags assoc-array leaf pointers that reference nested keyrings.
- `key_set_index_key()` computes domain tags and hashes for indexed lookup.
- `keyring_search_context` drives direct or iterative search through `keyring_search_rcu()` and `keyring_search()`.
- Link APIs include `__key_link_lock()`, `__key_link_begin()`, `__key_link()`, `__key_link_end()`, `key_link()`, `key_unlink()`, `key_move()`, and `keyring_clear()`.
- Restriction APIs include `restrict_link_reject()` and `keyring_restrict()`.

## Control Flow

Instantiation initializes the assoc array and publishes eligible names in the current user namespace. Search can directly find an index key in one keyring or recursively traverse nested keyrings up to `KEYRING_SEARCH_MAX_DEPTH`, checking state, expiry, permissions, and match functions along the way. Found keys get a usage reference and possession state propagated from the root keyring.

Linking locks the destination keyring, serializes keyring-to-keyring links to prevent cycles, preallocates an assoc-array edit, reserves link quota, checks restrictions and cycles, applies the edit, and sends notifications. Unlink and clear create assoc-array delete/clear edits and release link quota. Move locks both keyrings in address order, unlinks from one and links to the other while checking exclusive and cycle constraints.

## Dependencies

The file depends on assoc-array internals, key core lifecycle and quota APIs, permission checks, RCU traversal, user namespaces, network namespace key domains, LSM-mediated permission through callers, and GC hooks. It uses current credentials and namespace context for named keyring publication and lookup.

## Integration Points

`key.c` uses keyring internals to create/update keys and instantiate into keyrings. `process_keys.c` uses `keyring_alloc()`, `find_keyring_by_name()`, and search APIs to build user/session keyrings. `request_key.c` uses link internals to attach under-construction keys. `gc.c` calls `keyring_gc()` and `keyring_restriction_gc()`. `keyctl.c` exposes link, unlink, move, clear, search, read, and restriction operations to userspace.

## Risks

Recursive search must avoid unbounded depth and permission bypasses through nested keyrings. Link/move locking must prevent both deadlock and cycle creation. Assoc-array edit cancellation must restore quota when a prepared link is not applied. Restrictions can hold key references, so restriction cycles are checked to avoid GC leaks. Domain tags isolate network/user namespace domains; wrong tag selection can make keys visible in the wrong domain.

## Test/Build Signals

Tests should cover keyring creation, named session join lookup, direct and recursive search, possession propagation, permission-denied search, link replacement, unlink, move with and without `KEYCTL_MOVE_EXCL`, cycle rejection, depth-limit `-ELOOP`, restriction reject behavior, keyring read serial output, and GC removal of expired/revoked links.
