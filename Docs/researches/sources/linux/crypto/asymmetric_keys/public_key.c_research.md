# Research: sources/linux/crypto/asymmetric_keys/public_key.c

## Purpose
Implements the in-software asymmetric key subtype used by the kernel keyring system. It translates parsed key material plus encoding/hash parameters into concrete crypto algorithms for query, sign, verify, encrypt, and decrypt operations.

## Important APIs/data structures
- `public_key_free()` and `public_key_destroy()`: destroy key material and optional signature payload.
- `software_key_determine_akcipher()`: maps `(pkey_algo, encoding, hash_algo, op)` to a kernel crypto algorithm name and determines whether the operation is signature-oriented.
- `software_key_query()`: reports supported operations and buffer sizes.
- `software_key_eds_op()`: executes encrypt/decrypt/sign operations.
- `public_key_verify_signature()`: performs signature verification with a `struct public_key_signature`.
- Exported `struct asymmetric_key_subtype public_key_subtype`.

## Control flow
- Query or operation dispatch begins through the subtype hooks selected by the base asymmetric key type.
- `software_key_determine_akcipher()` validates legal combinations, for example RSA `pkcs1`, ECDSA `x962`/`p1363`, GOST raw mode, and ML-DSA raw mode.
- Key material is repacked into the layout expected by `crypto_sig_*` or `crypto_akcipher_*` setters.
- Signature operations allocate a `crypto_sig`; raw encrypt/decrypt allocate a `crypto_akcipher`.
- `public_key_verify_signature()` also checks that the declared signature algorithm matches the key algorithm, with a specific ECDSA curve-name exception.

## Dependencies
- Kernel crypto `akcipher` and `sig` APIs.
- Key payload conventions from the asymmetric-subtype/keyring infrastructure.
- `public_key_signature_free()` from `signature.c`.

## Integration points
- X.509 and PKCS#8 parsers populate `prep->payload` with `public_key_subtype`.
- PKCS#7 and X.509 verification call `public_key_verify_signature()` to validate content and certificate signatures.
- Query and eds operations surface through keyctl-style asymmetric key operations.

## Risks
- Algorithm-name construction is policy-sensitive; invalid encoding/hash combinations are rejected early and control which backend is selected.
- Private keys are accepted for some operations and verification paths, so caller intent depends on correct subtype dispatch.
- The file assumes the packed key format expected by lower crypto backends stays stable.

## Test/build signals
- Build signal: compiled when `CONFIG_ASYMMETRIC_PUBLIC_KEY_SUBTYPE` is enabled.
- Runtime signal: exports `public_key_free`, `public_key_verify_signature`, and `public_key_subtype`.
- Indirect test signal: central to X.509, PKCS#7, and FIPS signature selftests.
