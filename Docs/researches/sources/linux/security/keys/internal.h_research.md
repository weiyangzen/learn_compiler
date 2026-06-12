# Research: sources/linux/security/keys/internal.h

## Purpose

This header is the private contract shared by the key subsystem implementation files. It declares core global state, quota tracking structures, keyring search context, keyring mutation helpers, process-key helpers, request-key helpers, garbage-collection hooks, permission helpers, keyctl dispatch targets, and configuration-dependent stubs.

## Important APIs/Data Structures

- `struct key_user` tracks per-UID key usage, instantiated counts, quota counts, quota bytes, and construction serialization.
- `struct keyring_search_context` carries the index key, credentials, match data, search flags, iterator, result, possession state, and current time for keyring traversal.
- Search flags include state checking, recursion, permission skipping, expired-key skipping, update-time suppression, and depth-loop detection.
- Declarations cover `key_alloc()` support state (`key_jar`, `key_serial_tree`, `key_construction_mutex`), keyring link internals, process keyring installation, request-key construction, GC scheduling, permission checking, and keyctl operations.
- Inline helpers include `notify_key()`, `key_permission()`, `key_is_dead()`, feature stubs, and optional `key_check()`.

## Control Flow

The header itself has no standalone runtime path, but it shapes control flow across the subsystem. Most C files include it to share common search/mutation helpers and to dispatch optional features through compile-time stubs. Permission calls generally pass through `key_permission()` to `key_task_permission()`. Notification calls are compiled into `post_watch_notification()` only when key notifications are enabled.

## Dependencies

It depends on Linux credential, key type, task work, keyctl, refcount, watch queue, compat, memory, and vmalloc headers. It also relies on public key subsystem types such as `struct key`, `struct key_type`, `struct keyring_index_key`, `key_ref_t`, `struct key_tag`, and `struct assoc_array_edit`.

## Integration Points

Every listed key subsystem source file except the encrypted-key local header uses this header directly or indirectly. `keyctl.c` relies on the declared syscall helper targets. `process_keys.c` and `request_key.c` share process search and request authorization declarations. `gc.c` uses the key death and keyring GC helpers. `keyring.c` exports mutation internals to `key.c` and `request_key.c`.

## Risks

Because this header exposes private internals, mismatched locking assumptions are a major risk. Functions annotated with `__acquires`/`__releases` require callers to follow begin/end patterns exactly. Feature stubs must preserve syscall ABI expectations by returning `-EOPNOTSUPP` when disabled. `key_is_dead()` is used by GC and keyring cleanup, so changes to its semantics affect expiry, invalidation, and domain removal globally.

## Test/Build Signals

Compile coverage should include configurations with and without persistent keyrings, Diffie-Hellman keyctl support, asymmetric keys, notifications, compat, and key debugging. Sparse/lockdep annotations are useful for validating link/move lock pairing. Runtime tests should exercise keyctl options whose implementations may be real or stubbed depending on configuration.
