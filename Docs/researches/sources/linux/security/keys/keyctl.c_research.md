# Research: sources/linux/security/keys/keyctl.c

## Purpose

This file implements the userspace syscall interface for Linux keys. It defines the `add_key`, `request_key`, and multiplexed `keyctl` syscalls, translating user pointers and syscall options into internal key lifecycle, keyring, request-key, permission, persistence, public-key, notification, and security-label operations.

## Important APIs/Data Structures

- `SYSCALL_DEFINE5(add_key)` creates or updates a key in a target keyring.
- `SYSCALL_DEFINE4(request_key)` searches process keyrings and optionally triggers construction.
- `SYSCALL_DEFINE5(keyctl)` dispatches `KEYCTL_*` options to helper functions.
- `keyrings_capabilities` reports feature bits for persistent keyrings, DH, public keys, big keys, invalidation, restrictions, move, namespace names/tags, and notifications.
- Helper functions cover get ID, join session, update, revoke, invalidate, clear, link, unlink, move, describe, search, read, chown, setperm, instantiate, reject, set default request keyring, timeout, assume authority, get security, session-to-parent, restrict, watch, and capabilities.

## Control Flow

Each syscall first copies bounded strings or payloads from userspace, resolves key IDs through `lookup_user_key()`, checks or delegates permission checks, then calls the relevant internal primitive. Add-key resolves a writable keyring and calls `key_create_or_update()`. Request-key resolves an optional destination, locks the key type, calls `request_key_and_link()`, waits for construction, and returns the serial. The keyctl dispatcher switches on the numeric option and forwards arguments after casting to the expected types.

Instantiation flows require an assumed request-key authorization key. `keyctl_instantiate_key_common()` validates the active auth token, copies payload data, selects the destination keyring from the requested ring or the auth record, calls `key_instantiate_and_link()`, and clears authority on success. Rejection follows the same auth path but calls `key_reject_and_link()` with a validated errno.

## Dependencies

This file depends on process-key lookup, core lifecycle APIs, keyring APIs, request-key auth payloads, LSM security label hooks, credential update APIs, user-copy helpers, iov iterators, optional DH/public-key/persistent/notification implementations, and capability checks.

## Integration Points

It is the primary userspace entry point into the files in this work item. `keyctl_read_key()` calls key type `.read`; `keyctl_restrict_keyring()` reaches keyring restrictions; `keyctl_get_persistent()` is dispatched when persistent keyrings are enabled; `keyctl_pkey_*()` calls are delegated to `keyctl_pkey.c`; request-key authority connects to `request_key.c` and the request-key auth key type.

## Risks

The syscall boundary is sensitive to user-copy length checks, integer bounds, and avoiding kernel pointer exposure. Permission rules differ by operation; for example read can be granted by possession/search, unlink skips permissions on the removed key, and sysadmin has special override paths for some root-manageable keys. Request-key authority must not instantiate the wrong target serial. `session_to_parent` mutates another task's credentials through task work and has strict parent/credential checks. Optional keyctl commands must return stable errors when disabled.

## Test/Build Signals

Runtime tests should cover all keyctl operations, malformed user pointers, overlong descriptions/payloads, denied permissions, special keyring IDs, request-key instantiation and rejection, `KEYCTL_MOVE_EXCL`, restrictions, capability reporting, and disabled-feature `-EOPNOTSUPP` returns. Build matrices should include `CONFIG_PERSISTENT_KEYRINGS`, `CONFIG_KEY_DH_OPERATIONS`, `CONFIG_ASYMMETRIC_KEY_TYPE`, `CONFIG_BIG_KEYS`, and `CONFIG_KEY_NOTIFICATIONS`.
