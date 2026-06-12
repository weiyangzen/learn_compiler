# Research: sources/linux/drivers/s390/crypto/pkey_uv.c

## Purpose

This file implements the Ultravisor secret backed pkey handler. It recognizes UV secret tokens, retrieves protected secret material from the Ultravisor by secret ID, maps UV secret types to pkey protected-key sizes and key types, and verifies that referenced secrets exist with the expected type.

## Important APIs/Data Structures

The private token format is `struct uvsecrettoken`, a packed non-CCA token with version `TOKVER_UV_SECRET`, a UV secret type, secret length, and `UV_SECRET_ID_LEN` identifier. The registered `uv_handler` supports `PKEY_TYPE_UVSECRET` and provides key-to-protected-key and verify callbacks.

The file keeps one preallocated `struct uv_secret_list *uv_list` protected by `uv_list_mutex` for calls to `uv_find_secret()`.

## Control Flow

`is_uv_key()` validates token size, non-CCA token type, UV secret token version, and a whitelist of UV secret types covering AES, XTS, HMAC, and ECDSA variants. `uv_get_size_and_type()` maps each UV secret type to the expected protected-key output size and pkey key type.

`uv_key2protkey()` computes expected size, checks caller buffer capacity, retrieves metadata with `uv_find_secret()`, retrieves bytes with `uv_retrieve_secret()`, verifies the retrieved type, and optionally returns the mapped key type through `keyinfo`. `uv_verifykey()` checks the metadata path without retrieving secret bytes, then reports `PKEY_TYPE_UVSECRET`, a derived key bit size when possible, and stores the mapped pkey key type in `flags`.

## Dependencies

The implementation depends on Ultravisor APIs and feature data from `asm/uv.h`, protected-virtualization checks through `is_prot_virt_guest()`, CPU feature matching for `S390_CPU_FEATURE_UV`, pkey constants and handler registration from `pkey_base.h`, and AES wrapping-key verification pattern sizing from the shared pkey/CCA definitions.

## Integration Points

The module registers with the pkey core only for protected-virtualization guests that advertise `BIT_UVC_CMD_RETR_SECRET`. Once registered, generic pkey conversion paths can use UV secret tokens as a source of protected key material without selecting APQNs.

## Risks

The shared `uv_list` buffer serializes metadata lookups and must be allocated before handler registration. `uv_key2protkey()` does not explicitly call `is_uv_key()` before casting the token, so callers must route only recognized tokens or provide sufficient length checks through the pkey core. The output size and reported key type must stay synchronized with UV secret type definitions. `pkey_uv_exit()` uses `kvfree()` for a `kmalloc_obj()` allocation, which is valid but worth noticing during allocation changes.

## Test/Build Signals

Build requires UV and pkey interfaces. Module init should return `-ENODEV` outside protected virtualization or when retrieve-secret is unavailable. Runtime tests should cover each whitelisted UV secret type, missing secret IDs, type mismatches between token and metadata, undersized output buffers, and verify-only metadata lookup. Successful conversion should set `*protkeylen` to the retrieved secret length and `keyinfo` to the mapped pkey key type.
