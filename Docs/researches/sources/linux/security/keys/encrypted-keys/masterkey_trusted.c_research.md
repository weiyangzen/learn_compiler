# Research: sources/linux/security/keys/encrypted-keys/masterkey_trusted.c

## Purpose

This file bridges encrypted keys to trusted keys. It requests a trusted key by description and returns a direct pointer and length for the trusted key's decrypted in-kernel secret so encrypted keys can derive their encryption and authentication keys from it.

## Important APIs/Data Structures

- `request_trusted_key()` is the exported local helper declared by `encrypted.h`.
- `struct trusted_key_payload` supplies `key` and `key_len`, which are returned through output parameters.
- `request_key(&key_type_trusted, trusted_desc, NULL)` performs the lookup using the generic key request path.

## Control Flow

`request_trusted_key()` requests the trusted key. On success it takes the trusted key semaphore for reading, retrieves `tkey->payload.data[0]`, stores the key pointer and length in caller-provided outputs, and returns the referenced key with its semaphore still read-locked. On failure it returns the error pointer from `request_key()`.

## Dependencies

The file depends on trusted-key type definitions from `<keys/trusted-type.h>`, encrypted-key support headers, and generic key request semantics. It assumes the trusted key payload is valid while the returned key remains referenced and read-locked.

## Integration Points

`encrypted.c` calls this helper from `request_master_key()` for master descriptions beginning with `trusted:`. The caller is responsible for calling `up_read(&mkey->sem)` and `key_put(mkey)` after deriving or verifying encrypted-key material.

## Risks

The function intentionally returns a borrowed pointer into the trusted key payload, so lock and lifetime discipline are critical. If a caller fails to release the read semaphore, future updates or revocation can block. If a caller uses the pointer after dropping the semaphore/reference, it can race with payload destruction or update.

## Test/Build Signals

This file builds only when trusted and encrypted key configuration permits the real helper. Runtime coverage should include encrypted-key creation/read/load with a `trusted:` master, plus error handling when `request_key()` cannot find the trusted key or trusted-key support is absent.
