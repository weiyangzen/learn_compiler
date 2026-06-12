# Research: sources/linux/crypto/asymmetric_keys/pkcs7_key_type.c

## Purpose
Defines a testing-oriented `pkcs7_test` key type that accepts a PKCS#7-wrapped payload, verifies the signature against trusted keys, discards the PKCS#7 wrapper, and instantiates the inner content as a user-style key payload.

## Important APIs/data structures
- Module parameter `pkcs7_usage`: selects the `enum key_being_used_for` verification usage.
- `pkcs7_view_content()`: temporary adapter that points `key_preparsed_payload` at the decoded inner content and delegates to `user_preparse()`.
- `pkcs7_preparse()`: verifies the PKCS#7 wrapper and uses `pkcs7_view_content()` as the content callback.
- `static struct key_type key_type_pkcs7`: key-type hooks built mostly on user-key helpers.

## Control flow
- On key instantiation, `pkcs7_preparse()` validates the configured `usage` value.
- It then calls `verify_pkcs7_signature(NULL, 0, prep->data, prep->datalen, VERIFY_USE_SECONDARY_KEYRING, usage, pkcs7_view_content, prep)`.
- If verification succeeds, `pkcs7_view_content()` temporarily swaps the preparsed data pointers and lets the generic user-key preparse logic store the inner blob.
- Module init registers the key type; module exit unregisters it.

## Dependencies
- Verification framework from `<linux/verification.h>`.
- User-key helpers from `<keys/user-type.h>`.
- Kernel key type registration infrastructure.

## Integration points
- Intended specifically for exercising the PKCS#7 parser/verification path with a convenient test key type.
- Uses the secondary trusted keyring as the trust source.

## Risks
- This file deliberately exposes a testing surface; misuse of the module parameter could select an unintended verification usage class.
- The content callback temporarily mutates `prep->data`/`prep->datalen`, so the handoff relies on careful save/restore behavior.

## Test/build signals
- Build signal: only compiled when `CONFIG_PKCS7_TEST_KEY` is enabled.
- Runtime signal: registration creates the `pkcs7_test` key type.
- The file itself is part of the PKCS#7 parser testing path rather than a general production key type.
