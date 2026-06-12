# Research: sources/linux/security/keys/keyctl_pkey.c

## Purpose

This file implements the asymmetric/public-key `keyctl` operations: query, encrypt, decrypt, sign, and verify. It parses operation metadata from userspace, resolves the key, validates buffer sizes against the key type's asymmetric query result, and calls the asymmetric operation hooks supplied by the key type.

## Important APIs/Data Structures

- `struct kernel_pkey_params` carries the resolved key, parsed `info` string, encoding, hash algorithm, operation code, and input/output lengths.
- `keyctl_pkey_params_parse()` accepts `enc=<encoding>` and `hash=<digest>` tokens, rejecting duplicates and unknown fields.
- `keyctl_pkey_query()` calls `key->type->asym_query()`.
- `keyctl_pkey_e_d_s()` handles encrypt, decrypt, and sign through `key->type->asym_eds_op()`.
- `keyctl_pkey_verify()` calls `key->type->asym_verify_signature()`.

## Control Flow

The query path copies the info string, parses it, looks up the key with search permission, verifies the key type supports `asym_query`, calls the query hook, and copies the result to userspace. Encrypt/decrypt/sign/verify first copy a `struct keyctl_pkey_params`, call the same parameter setup, query the key limits, validate requested lengths for the selected operation, copy input buffers from userspace, call the relevant key type operation, and copy output back for operations that produce output.

## Dependencies

The file depends on `lookup_user_key()`, generic key type asymmetric hooks, parser helpers, user-copy helpers, and memory allocation/freeing. It is compiled behind the asymmetric-key feature through declarations/stubs in `internal.h`.

## Integration Points

`keyctl.c` dispatches `KEYCTL_PKEY_QUERY`, `KEYCTL_PKEY_ENCRYPT`, `KEYCTL_PKEY_DECRYPT`, `KEYCTL_PKEY_SIGN`, and `KEYCTL_PKEY_VERIFY` to this file. Actual cryptographic behavior is delegated to whichever asymmetric key type owns the resolved key.

## Risks

The info parser stores pointers into the duplicated info buffer, so the buffer must live until the operation completes. Error paths must still call `keyctl_pkey_params_free()` because partial setup may own the info string or key reference. Size checks rely on the key type's query hook being accurate; otherwise userspace buffers or algorithm handlers may be mis-sized. Duplicate metadata tokens are rejected to avoid ambiguous operation parameters.

## Test/Build Signals

Build coverage requires `CONFIG_ASYMMETRIC_KEY_TYPE`; otherwise keyctl stubs should return `-EOPNOTSUPP`. Runtime tests should query a public key, attempt each operation with valid and oversized buffers, reject malformed `enc=`/`hash=` strings, reject duplicate options, and verify unsupported key types return `-EOPNOTSUPP`.
