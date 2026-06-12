# Research: sources/linux/security/keys/encrypted-keys/encrypted.c

## Purpose

This file implements the `encrypted` Linux key type. An encrypted key stores sensitive payload bytes in kernel memory, derives encryption and authentication keys from a `trusted:` or `user:` master key, and exposes only an ASCII encrypted datablob to userspace through the key read operation. It supports creating fresh random encrypted keys, loading existing encrypted blobs, optionally instantiating from user-supplied plaintext when configured, updating the master-key description, and registering/unregistering the key type at module lifetime boundaries.

## Important APIs/Data Structures

- `struct key_type key_type_encrypted` provides `.instantiate`, `.update`, `.destroy`, `.describe`, and `.read` operations for the generic key subsystem.
- `struct encrypted_key_payload` is allocated by `encrypted_key_alloc()` and laid out as a single allocation containing payload data, datablob fields, IV, encrypted bytes, and HMAC storage.
- `datablob_parse()` accepts the external command language: `new [format] master len [plaintext]`, `load [format] master len hex_blob`, and `update new-master`.
- `request_master_key()` dispatches to `request_trusted_key()` for `trusted:` masters or `request_user_key()` for `user:` masters.
- `get_derived_key()` derives separate `ENC_KEY` and `AUTH_KEY` SHA-256 outputs from the master key.
- `derived_key_encrypt()`, `derived_key_decrypt()`, `datablob_hmac_append()`, and `datablob_hmac_verify()` implement AES-CBC payload protection plus HMAC-SHA256 integrity.

## Control Flow

Initialization runs through `late_initcall(init_encrypted)`, which probes AES-CBC sizes with `aes_get_sizes()` and then registers `key_type_encrypted`. Instantiation copies the user payload, parses it, allocates a payload object with quota reservation, and either decrypts a provided blob, decodes user-supplied plaintext, or fills the payload from kernel randomness. Loading a blob hex-decodes IV, ciphertext, and HMAC, requests the master key, verifies the HMAC, derives the encryption key, and decrypts the ciphertext into the payload.

Reads run in the opposite direction. `encrypted_read()` computes the required ASCII size, requests the current master key, derives the encryption key, encrypts the in-memory plaintext into the payload's encrypted buffer, appends an HMAC over the datablob, formats everything as hex, and copies the ASCII blob to the caller-provided buffer. Updates parse only the `update` form, validate that the master-key class prefix does not change, allocate a replacement payload, copy the old plaintext and IV, and publish the replacement with RCU.

## Dependencies

This file depends on the generic key core (`struct key`, key type registration, RCU key payload publication, quota reservation), user keys (`key_type_user` and `user_key_payload_locked()`), optional trusted keys through `request_trusted_key()`, and Linux crypto APIs for SHA-256, HMAC-SHA256, AES-CBC skcipher requests, scatterlists, random bytes, and constant-time digest comparison. It also depends on `ecryptfs_format.h` for the eCryptfs payload layout.

## Integration Points

Userspace reaches this code through `add_key()`, `keyctl_update()`, and `keyctl_read()` once the key type is registered. Master keys are resolved with `request_key()` against the user or trusted key types. The payload is published through `rcu_assign_keypointer()` and cleaned by `encrypted_destroy()` or `encrypted_rcu_free()`. The `.describe = user_describe` hook reuses the user-key description formatter for proc/keyctl descriptions.

## Risks

The security boundary depends on strict datablob parsing, length validation, and HMAC verification before decrypting loaded ciphertext. The plaintext remains in kernel memory by design, so every error path must use sensitive-freeing and explicit zeroing correctly. Master-key semaphores are held across direct payload pointer use, so missing `up_read()` or `key_put()` would leak references or deadlock. The update path intentionally allows only the master description to change; accepting a master type change would alter trust semantics. The optional `user_decrypted_data` module parameter weakens the usual random-key instantiation model and is gated by configuration.

## Test/Build Signals

Build coverage requires `CONFIG_ENCRYPTED_KEYS` plus crypto support for `cbc(aes)` and SHA-256/HMAC helpers. Runtime smoke tests should cover `add_key encrypted ... new`, `add_key encrypted ... load`, `keyctl read`, `keyctl update`, bad HMAC rejection, malformed length/hex rejection, eCryptfs description validation, `enc32` length validation, and behavior when trusted-key support is unavailable. Registration failures should surface if AES-CBC cannot be allocated.
