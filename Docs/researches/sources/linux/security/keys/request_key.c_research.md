# Research: sources/linux/security/keys/request_key.c

## Purpose

This file implements the request-key miss path. It searches process keyrings for a requested key, optionally constructs a new under-construction key, creates an authorization key for a usermode or type-specific actor, runs `/sbin/request-key` or a key type callback, caches successful lookups, waits for construction, and handles negative instantiation on failure.

## Important APIs/Data Structures

- `request_key_and_link()` is the main search-or-construct function.
- `request_key_tag()`, `request_key_with_auxdata()`, and `request_key_rcu()` are exported convenience wrappers.
- `construct_get_dest_keyring()` selects where a newly requested key should be cached based on `cred->jit_keyring`.
- `construct_alloc_key()` creates an under-construction key and links it to the destination keyring while avoiding duplicate construction races.
- `construct_key()` creates a request-key auth key and invokes either the key type's `.request_key` actor or `call_sbin_request_key()`.
- `complete_request_key()` completes construction success/failure and revokes or negates as appropriate.
- `wait_for_key_construction()` waits on `KEY_FLAG_USER_CONSTRUCT`.

## Control Flow

`request_key_and_link()` prepares a search context, lets the key type preparse match data, checks the per-task cache, and searches process keyrings under RCU. If a key is found, it optionally verifies link permission and links it to the destination. If no key is found and callout info is available, `construct_key_and_link()` selects a destination keyring, allocates or finds an in-progress construction under the per-user construction lock, and runs the construction actor for newly allocated keys.

The default actor creates a temporary `_req.<serial>` session keyring, links the authorization key into it, builds the `/sbin/request-key` argument list with key serial, UID/GID, and default keyring serials, runs the helper with that session keyring, and decides success based on whether the target key became valid. Failures complete the request by negative instantiation with the default timeout.

## Dependencies

The file depends on process keyring search, key allocation/link internals, request-key auth key type helpers, usermode helper infrastructure, credential/session keyring installation, key validation, key type match/request callbacks, work flags on task structs, and optional requested-key caching.

## Integration Points

`keyctl request_key` and in-kernel `request_key()` users enter through these APIs. Encrypted keys call `request_key()` indirectly for master keys. `keyctl_instantiate`, `keyctl_reject`, and `keyctl_assume_authority` in `keyctl.c` complete or control keys that this file places under construction. `process_keys.c` lets authorized constructors search the original requestor's keyrings.

## Risks

Duplicate construction races are subtle: a second requester may find an in-progress key and must link/wait rather than create another. Destination keyring selection must enforce write permission except for requestor-keyring semantics used by upcalls. Usermode helper argument construction exposes keyring serials and relies on the helper to instantiate or reject. Negative keys intentionally cache failure and can affect later requests until expiry. The RCU wrapper must not sleep and ignores under-construction keys.

## Test/Build Signals

Runtime tests should cover successful existing-key lookup, no-callout `-ENOKEY`, usermode helper success, helper failure causing a negative key, duplicate parallel requests sharing one construction, default destination keyring policies, requestor keyring behavior, interrupted waits, and `request_key_rcu()` from RCU-safe contexts. Configurations with `CONFIG_KEYS_REQUEST_CACHE` should show cache hits after successful requests.
