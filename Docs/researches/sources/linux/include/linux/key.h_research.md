# Research: sources/linux/include/linux/key.h

## Purpose
This header exposes the in-kernel key/keyring object model when `CONFIG_KEYS` is enabled. It defines key identity, permissions, payload storage, key references with possession tagging, allocation flags, keyring mutation/search entry points, and no-op stubs for builds without key support.

## Important APIs/Data Structures
`key_serial_t` and `key_perm_t` are the external handle and permission mask types. Permission bits are split across possessor, user, group, and other classes; `enum key_need_perm` describes lookup-time requirements and override modes.
`struct key` is the central refcounted object. It stores serial identity, owner/quota/security data, expiry/revocation time, UID/GID, permission bits, state, flags, key type/domain/description index data, payload or keyring assoc-array contents, and optional keyring link restrictions.
`struct keyring_index_key`, `struct key_tag`, `union key_payload`, `key_ref_t`, and `struct key_restriction` support keyed lookup, domain scoping, RCU payload management, possession-aware references, and restricted keyring linking.
Major APIs include `key_alloc()`, `key_put()`, `key_get()`, `request_key*()`, `key_create*()`, `key_update()`, `key_link()`, `key_move()`, `key_unlink()`, `keyring_alloc()`, `keyring_search()`, `lookup_user_key()`, and payload RCU helpers.

## Control Flow
Callers allocate or request keys, optionally wait for construction with `wait_for_key_construction()`, validate state with `key_validate()` or `key_is_positive()`, then link/search/update keys through keyrings. References are manually managed with `key_get()`, `key_put()`, and `key_ref_put()`.
Payload access is expected to follow locking or RCU discipline via `dereference_key_rcu()`, `dereference_key_locked()`, and `rcu_assign_keypointer()`. Disabled builds compile most entry points to harmless stubs, so callers can keep conditional code smaller.

## Dependencies
The header depends on core Linux types, lists, rbtrees, RCU, sysctl, semaphores, atomics, assoc arrays, refcounts, time64, and kernel UID/GID support. Network namespace helpers are gated by `CONFIG_NET`.

## Integration Points
It integrates with credentials and user namespaces (`install_thread_keyring_to_cred()`, `key_fsuid_changed()`, `key_fsgid_changed()`, `key_free_user_ns()`), key types supplied elsewhere, security blobs, quota accounting, key notifications, and keyring restrictions for trusted key material.

## Risks
The low bit of `key_ref_t` encodes possession, so treating it as a normal pointer is unsafe. Payload data length may differ from the RCU-dereferenced payload's own length. Permission and restriction bypass flags can weaken keyring policy if used casually. State reads rely on acquire semantics paired with instantiation.

## Test/Build Signals
Coverage should include `CONFIG_KEYS=y` and disabled builds, key/keyring lifecycle tests, permission-denial paths, request-key upcalls, network-domain lookups, RCU payload replacement, and link restriction enforcement. Build failures often indicate missing `struct key_type`, credential, or namespace dependencies in consumers.
