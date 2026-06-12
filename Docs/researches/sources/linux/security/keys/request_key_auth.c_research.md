# Research: sources/linux/security/keys/request_key_auth.c

## Purpose
Implements the internal `.request_key_auth` key type used by the Linux key retention service to authorize userspace upcalls, such as `/sbin/request-key`, to instantiate a pending key on behalf of the original requester. The file creates short-lived authorization keys carrying callout data, original credentials, target key, destination keyring, and request metadata.

## Important APIs and Data Structures
- `key_type_request_key_auth` registers the hidden key type with preparse, instantiate, describe, revoke, destroy, and read handlers.
- `struct request_key_auth` is the payload object installed through `rcu_assign_keypointer()`.
- `request_key_auth_new()` allocates an authorization payload, inherits nested request context when `current_cred()->request_key_auth` is present, allocates a key named by the target serial in hex, and instantiates it.
- `key_get_instantiation_authkey()` searches current process keyrings for an authorization key matching a target key serial.
- Payload lifetime is managed with key refs, credential refs, `call_rcu()`, and `free_request_key_auth()`.

## Control Flow
Creation starts in `request_key_auth_new()`: allocate `struct request_key_auth`, copy callout info, select either current credentials or inherited request credentials, hold the target and destination keyring, allocate a `.request_key_auth` key, and instantiate it with the payload. Reading returns raw callout info. Revocation and destruction clear the key payload pointer and defer freeing until after RCU readers finish. Lookup builds a hex target serial description and calls `search_process_keyrings_rcu()`.

## Dependencies
Depends on keyring internals from `internal.h`, `keys/request_key_auth-type.h`, RCU key payload helpers, current credentials, `search_process_keyrings_rcu()`, and key allocation/instantiation APIs.

## Integration Points
The key type integrates with the request-key upcall path and the keyctl instantiation path. Its payload gives the instantiating process enough context to operate on the target key and destination keyring while preserving the original requester credentials.

## Risks
The file is sensitive to RCU lifetime rules and reference balancing for `target_key`, `dest_keyring`, and `cred`. Revoking an already-null payload would be unsafe if callers violated key state assumptions. The authorization key description is derived from the target serial, so any lookup behavior change must preserve the hex-string contract.

## Test/Build Signals
Build coverage comes from `CONFIG_KEYS`. Runtime signals include successful request-key upcalls, correct `keyctl_read()` callout data, and expected `-ENOKEY` or `-EKEYREVOKED` behavior for missing or revoked authorization keys.
