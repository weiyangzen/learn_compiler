# Research: sources/linux/include/linux/key-type.h

## Purpose
`key-type.h` defines the implementation-facing interface for Linux key types, including payload preparsing, matching, instantiation, update, revocation, reading, request-key handling, restrictions, and asymmetric crypto operations.

## Important APIs and Data Structures
With `CONFIG_KEYS`, important structures are `struct key_preparsed_payload`, `struct key_match_data`, and `struct key_type`. `struct key_type` contains callbacks for description validation, payload preparse/free, instantiate, update, match preparse/free, revoke, destroy, describe, read, request-key, restriction lookup, asymmetric operations, and internal registration fields. APIs include `register_key_type()`, `unregister_key_type()`, `key_payload_reserve()`, `key_instantiate_and_link()`, `key_reject_and_link()`, `complete_request_key()`, `key_negate_and_link()`, and `generic_key_instantiate()`.

## Control Flow
Key creation prepares a payload with raw data, default quota length, optional type preparse, then calls instantiate or update. Matching can preparse search criteria before comparing keys. Revocation and destruction callbacks clean payload state. Request-key can be handled internally by a type or delegated to userspace machinery.

## Dependencies
The header depends on `linux/key.h` and errno definitions, and conditionally on key management being enabled.

## Integration Points
Keyrings, user/session keys, security modules, filesystem authentication, asymmetric key types, and crypto verification code implement or consume `struct key_type`. `key_type_keyring` is the built-in keyring type.

## Risks
Quota accounting must be correct via `def_datalen` or `key_payload_reserve()`. Update callbacks must modify payload under the key semaphore. Preparse callbacks that allocate data must supply matching free callbacks. Request-key actors must not return before instantiation completes.

## Test/Build Signals
Build signals include `CONFIG_KEYS` and asymmetric key configurations. Runtime signals include key type registration, add/update/search/read/revoke flows, quota enforcement, request-key completion, and asymmetric signature operations.
