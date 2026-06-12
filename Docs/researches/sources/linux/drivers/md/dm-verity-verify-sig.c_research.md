# Research: sources/linux/drivers/md/dm-verity-verify-sig.c

## Purpose
`dm-verity-verify-sig.c` implements optional dm-verity root-hash signature verification. It parses a table option that names a user key containing a PKCS#7 signature, verifies the root hash against trusted keyrings, and manages an optional dm-verity-specific keyring.

## Important APIs/Data Structures
- Module parameters `keyring_unsealed` and `require_signatures` control whether the `.dm-verity` keyring is sealed and whether unsigned root hashes are rejected.
- `verity_verify_is_sig_opt_arg()` recognizes `root_hash_sig_key_desc`.
- `verity_verify_sig_parse_opt_args()` fetches signature bytes from a user key and stores the key description in `v->signature_key_desc`.
- `verity_verify_root_hash()` verifies root hash data with `verify_pkcs7_signature()` against configured keyrings.
- `verity_verify_sig_opts_cleanup()` releases parsed signature bytes.
- `dm_verity_verify_sig_init()` and `dm_verity_verify_sig_exit()` allocate/restrict/revoke the `.dm-verity` keyring.

## Control Flow
During dm-verity table parsing, the signature option consumes one argument: a key description. The code requests that user key, copies its payload into `dm_verity_sig_opts`, and remembers the key description. After the root hash string is parsed, dm-verity calls `verity_verify_root_hash()`. Missing signature data is accepted unless `require_signatures` is set. Present signatures are checked against the secondary keyring when configured, then platform keyring when configured, then the `.dm-verity` keyring if it contains keys and is restricted. Module init creates and optionally seals that keyring.

## Dependencies
This file depends on device-mapper argument helpers, Linux key/user-key APIs, `verify_pkcs7_signature()`, module parameters, and `dm-verity.h`/`dm-verity-verify-sig.h`. Kconfig controls secondary and platform keyring usage.

## Integration Points
`dm-verity-target.c` calls the option parser, root-hash verifier, cleanup function, and init/exit hooks. When verification succeeds, dm-verity may later store the signature in `struct dm_verity` and expose it to LSMs from the target preresume hook.

## Risks
The signature option references mutable user key payloads at construction time; the code copies bytes while holding the key semaphore to avoid later changes. `require_signatures` changes compatibility by rejecting unsigned tables. If the `.dm-verity` keyring is left unsealed, key-management policy is broader. Error propagation sets generic target errors, so diagnostics may hide the precise key failure cause.

## Test/Build Signals
Built into `dm-verity.o` when `CONFIG_DM_VERITY_VERIFY_ROOTHASH_SIG=y`. Validation should cover missing signatures with `require_signatures` on/off, invalid key descriptions, revoked/empty user keys, valid signatures in secondary/platform/dm-verity keyrings, duplicate signature options, and init/exit keyring lifecycle.
