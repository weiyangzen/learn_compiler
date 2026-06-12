# Research: sources/linux/security/keys/encrypted-keys/ecryptfs_format.c
## Purpose
This file provides helper functions for formatting encrypted-key payloads as eCryptfs authentication tokens.

## Important APIs/Data Structures
- `ecryptfs_get_auth_tok_key()` returns the session key encryption key buffer inside `struct ecryptfs_auth_tok`.
- `ecryptfs_get_versions()` returns supported eCryptfs major, minor, and optional file version values.
- `ecryptfs_fill_auth_tok()` initializes token version, type, signature, key byte count, flags, empty encrypted session key, SHA-512 hash algorithm, and non-persistent password flag.
- All helpers are exported symbols.

## Control Flow
`ecryptfs_fill_auth_tok()` composes the packed version from major/minor values, copies the key description into the password signature, sets session-key-encryption-key metadata, leaves salt/key initialization to callers, clears encrypted-key size, and sets default hash/flags.

## Dependencies
The file depends on Linux eCryptfs structures/constants through `ecryptfs_format.h`, string helpers, and export-symbol infrastructure.

## Integration Points
The encrypted keys implementation links this helper to generate eCryptfs-compatible payloads. External kernel users can use the exported helpers.

## Risks
The token layout must remain compatible with eCryptfs expectations. The helper intentionally does not initialize salt or key bytes, so callers must fill secret material correctly. SHA-512 is hardcoded with a TODO for policy parameterization.

## Test/Build Signals
Signals include exported symbol availability, correct version values, filled token signatures matching key descriptions, expected flags/hash algorithm, and eCryptfs consuming generated tokens successfully.
