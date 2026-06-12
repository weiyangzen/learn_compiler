# Research: sources/linux/crypto/mldsa.c

## Purpose
Registers ML-DSA signature-verification algorithms for the three standardized strength levels. The implementation is verification-only: it stores a public key, rejects private-key and signing requests, and forwards verification to the shared ML-DSA library.

## Important APIs/data structures
`struct crypto_mldsa_ctx` contains a fixed-size public-key buffer large enough for all supported variants, the selected `enum mldsa_alg` strength, the actual key length, and a `key_set` flag. Core callbacks are `crypto_mldsa_verify()`, `crypto_mldsa_set_pub_key()`, `crypto_mldsa_key_size()`, `crypto_mldsa_max_size()`, and the three per-strength init functions.

## Control flow
Module initialization registers three `sig_alg` descriptors: `mldsa44`, `mldsa65`, and `mldsa87`. Each transform init selects its strength and clears `key_set`. Public-key setup validates the exact key length for that strength and copies the key into context. Verification then checks that a key has been installed and delegates to `mldsa_verify()`. Signing and private-key setup always fail with `-EOPNOTSUPP`, and module exit unregisters all three algorithms.

## Dependencies
Depends on the internal signature-algorithm registration API and the shared ML-DSA library exposed through `<crypto/mldsa.h>`. The file is otherwise self-contained and does not manage child transforms or external templates.

## Integration points
This module is the Crypto API face of the ML-DSA library. Signature consumers can allocate a `crypto_sig` transform by algorithm name, feed it a public key, and verify detached signatures without knowing the details of the underlying ML-DSA implementation.

## Risks
The implementation deliberately omits signing, so any caller expecting a full asymmetric signature provider must handle `-EOPNOTSUPP`. Correctness depends on the shared library's `mldsa_verify()` semantics and on exact key-size matching for each strength. Because the public key is copied into a fixed buffer, future parameter-set changes would require code updates to maintain sizing invariants.

## Test/build signals
Build confidence comes from clean registration of all three algorithms and the presence of the ML-DSA library symbols. Runtime signals are successful public-key installation, correct max-size reporting per strength, and expected accept/reject behavior on known-good and known-bad ML-DSA verification vectors.
