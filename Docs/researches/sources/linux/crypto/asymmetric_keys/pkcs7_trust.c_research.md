# Research: sources/linux/crypto/asymmetric_keys/pkcs7_trust.c

## Purpose
Validates whether a previously parsed and internally verified PKCS#7 message chains back to a trusted asymmetric keyring.

## Important APIs/data structures
- `pkcs7_validate_trust_one()`: validates one signer chain.
- `pkcs7_validate_trust()`: iterates over all `signed_infos` and returns the highest-priority result.
- Uses signer state in `struct pkcs7_signed_info` and certificate chain links in `struct x509_certificate`.

## Control flow
- For each signer, `pkcs7_validate_trust_one()` first short-circuits cached unsupported-crypto state.
- It walks upward from `sinfo->signer` through `x509->signer`, marking `seen` to avoid repeated work.
- At each step it tries to find an identical trusted key via `find_asymmetric_key(trust_keyring, x509->id, x509->skid, NULL, false)`.
- If no exact cert is trusted, it tries the root certificate's authority IDs, then finally a direct match against the signed-info auth ID.
- Once a trusted key is found, it uses `verify_signature(key, sig)` to validate the child edge or direct signer.
- `pkcs7_validate_trust()` aggregates results across signers, preferring success over `-ENOPKG` and `-ENOKEY`, while returning hard failures immediately.

## Dependencies
- PKCS#7 parse structures from `pkcs7_parser.h`.
- Asymmetric key lookup from `find_asymmetric_key()`.
- Signature verification dispatch through `verify_signature()`.

## Integration points
- Intended to run after `pkcs7_verify()`, which verifies internal consistency and populates signer/certificate linkage.
- Used by selftests and higher-level verification paths that need trust intersection with a keyring.

## Risks
- The trust result depends on both certificate-chain construction and key-ID matching semantics.
- Caching through `seen` and `verified` reduces repeat work but makes stateful reuse of parsed messages sensitive to reset behavior.
- The final result intentionally distinguishes “no trusted path” from “crypto unavailable,” which callers must interpret correctly.

## Test/build signals
- Build signal: linked into `pkcs7_message.o`.
- Runtime signal: exports `pkcs7_validate_trust`.
- Indirect test signal: exercised by `selftest.c` and any PKCS#7 or PE verification flow that validates trust.
