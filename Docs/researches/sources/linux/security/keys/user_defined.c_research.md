# Research: sources/linux/security/keys/user_defined.c

## Purpose
Defines the userspace-facing `user` and `logon` key types. `user` stores arbitrary readable payloads, while `logon` stores similar secret payloads without a read operation and with stricter description format.

## Important APIs and Data Structures
- `key_type_user` and `key_type_logon` register key operations.
- `struct user_key_payload` stores payload length, RCU head, and inline data.
- Exported helpers include `user_preparse()`, `user_free_preparse()`, `user_update()`, `user_revoke()`, `user_destroy()`, `user_describe()`, and `user_read()`.
- `logon_vet_description()` requires a non-leading colon in logon key descriptions.

## Control Flow
Preparse validates non-empty data no larger than 32767 bytes, allocates an inline payload, and copies user data. Instantiate is handled by `generic_key_instantiate`. Update reserves quota, swaps in the new payload under RCU, and defers freeing the old payload. Revoke clears quota and RCU-clears payload. Destroy and preparse cleanup use sensitive frees. Read returns the full payload length and copies as much data as fits.

## Dependencies
Depends on key type APIs, quota reservation, RCU key payload helpers, `keys/user-type.h`, sequence output, and slab sensitive-free helpers.

## Integration Points
Other kernel code can reuse these exported helpers for key types with user-like payloads. The `trusted` key type in this subset reuses `user_describe()` for description output.

## Risks
Payloads may contain secrets, so `kfree_sensitive()` and RCU cleanup must be preserved. `user_read()` assumes a positive key and valid payload under the key semaphore. The `logon` type security property depends on omitting `.read`.

## Test/Build Signals
Builds with key retention support. Runtime tests include add/update/read/revoke of `user` keys, unreadability of `logon` keys, description validation for `logon`, quota accounting, and payload-size boundary rejection.
