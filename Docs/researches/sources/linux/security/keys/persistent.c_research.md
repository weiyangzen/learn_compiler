# Research: sources/linux/security/keys/persistent.c

## Purpose

This file implements persistent per-UID keyrings. A persistent keyring is stored under a per-user-namespace register, can be retrieved by `KEYCTL_GET_PERSISTENT`, linked into a caller-specified destination keyring, and refreshed with a configurable inactivity timeout.

## Important APIs/Data Structures

- `persistent_keyring_expiry` defaults to three days.
- `key_create_persistent_register()` creates the hidden `.persistent_register` keyring for a user namespace.
- `key_create_persistent()` creates or finds `_persistent.<uid>` keyrings under the register.
- `key_get_persistent()` performs lookup/create, permission check, destination link, timeout refresh, and serial return.
- `keyctl_get_persistent()` validates the requested UID and destination keyring before delegating.

## Control Flow

`keyctl_get_persistent()` maps `_uid` in the current user namespace, allowing `-1` for current UID and requiring matching identity or `CAP_SETUID` for other UIDs. It resolves the destination keyring with write permission and verifies it is a keyring. `key_get_persistent()` builds the `_persistent.<uid>` index key, searches the namespace register if present, or takes `ns->keyring_sem` for writing to create the register and persistent keyring. Once found, it checks link permission on the persistent keyring, links it into the destination, sets the expiry timeout, and returns the persistent keyring serial.

## Dependencies

The file depends on user namespace keyring state, keyring allocation and link APIs, index-key hashing, `find_key_to_update()`, key permission checks, UID mapping/capability checks, and key timeout support.

## Integration Points

`keyctl.c` dispatches `KEYCTL_GET_PERSISTENT` here when `CONFIG_PERSISTENT_KEYRINGS` is enabled. `keyring.c` releases `persistent_keyring_register` from `key_free_user_ns()`. The created persistent keyrings use ordinary keyring storage and garbage collection.

## Risks

Persistent keyrings bypass normal quota with `KEY_ALLOC_NOT_IN_QUOTA`, so access control and namespace scoping are important. Register creation and lookup must be serialized on `ns->keyring_sem` to avoid duplicate persistent keyrings. Linking into the caller's destination requires both destination write permission and persistent link permission. Timeout refresh depends on successful linking; otherwise stale persistent rings may expire.

## Test/Build Signals

Build coverage requires `CONFIG_PERSISTENT_KEYRINGS`; disabled builds should expose the `-EOPNOTSUPP` stub. Runtime tests should cover current UID lookup, other UID denial, privileged other UID lookup, creation of the namespace register, repeat lookup returning the existing keyring, destination-not-keyring `-ENOTDIR`, and expiry refresh after successful link.
