# Research: sources/linux/crypto/asymmetric_keys/signature.c

## Purpose
Supplies generic asymmetric-key signature helper functions: freeing signature objects, querying subtype capabilities, and delegating signature verification through the selected asymmetric subtype.

## Important APIs/data structures
- `public_key_signature_free()`: releases auth IDs, signature bytes, optional digest buffer, and the wrapper object.
- `query_asymmetric_key()`: dispatches to `subtype->query`.
- `verify_signature()`: dispatches to `subtype->verify_signature`.
- Uses `struct public_key_signature`, `struct kernel_pkey_params`, and the key's selected `struct asymmetric_key_subtype`.

## Control flow
- `query_asymmetric_key()` and `verify_signature()` first validate that the key is of type `asymmetric`, has a subtype, and carries payload data.
- They then check whether the subtype implements the requested operation and return `-ENOTSUPP` if not.
- On success the call is forwarded directly into subtype-specific logic, usually `public_key_subtype`.

## Dependencies
- Asymmetric subtype interfaces from `<keys/asymmetric-subtype.h>`.
- Internal key payload conventions from `asymmetric_keys.h`.

## Integration points
- Called throughout the asymmetric verification stack, especially in `restrict.c`, `pkcs7_trust.c`, and the base key type.
- `public_key_signature_free()` is the common destructor used by PKCS#7, X.509, and public-key subtype cleanup paths.

## Risks
- Dispatch relies on subtype and payload initialization being correct; malformed keys fail late with generic errors.
- This file is thin glue, but it sits on the hot path for all asymmetric signature verification in the subset.

## Test/build signals
- Build signal: part of `asymmetric_keys.o`.
- Runtime signal: exports `public_key_signature_free`, `query_asymmetric_key`, and `verify_signature`.
- Indirectly exercised by every PKCS#7, X.509, and key-restriction verification flow.
