# Research: sources/linux/drivers/nvme/common/auth.c

## Purpose
`common/auth.c` implements shared NVMe DH-HMAC-CHAP and TLS PSK cryptographic helpers: sequence numbers, DH group/hash mapping, DHCHAP key parsing, HMAC/hash wrappers, Diffie-Hellman key generation, session-key derivation, generated PSK computation, PSK digest generation, and TLS PSK derivation.

## Important APIs/Data Structures
- Exported mapping helpers include `nvme_auth_dhgroup_name()`, `nvme_auth_dhgroup_kpp()`, `nvme_auth_dhgroup_id()`, `nvme_auth_hmac_name()`, `nvme_auth_hmac_id()`, and `nvme_auth_hmac_hash_len()`.
- Key helpers include `nvme_auth_extract_key()`, `nvme_auth_alloc_key()`, `nvme_auth_free_key()`, `nvme_auth_transform_key()`, and `nvme_auth_parse_key()`.
- Crypto helpers include `nvme_auth_hmac_init/update/final()`, `nvme_auth_augmented_challenge()`, `nvme_auth_gen_privkey()`, `nvme_auth_gen_pubkey()`, and `nvme_auth_gen_session_key()`.
- TLS helpers include `nvme_auth_generate_psk()`, `nvme_auth_generate_digest()`, and `nvme_auth_derive_tls_psk()`.

## Control Flow
Key parsing strips the `DHHC-1:<hash>:` prefix, base64-decodes the secret, verifies length and CRC, then stores key length and hash. DHCHAP helpers transform retained keys by NQN when needed, compute augmented challenges with HMAC over challenges, and derive session keys by hashing the DH shared secret. TLS support computes generated PSK from challenges, encodes a digest over host/subsystem NQNs, and derives a TLS 1.3 PSK through HKDF extract/expand-label.

## Dependencies
The file depends on Linux crypto primitives for HMAC SHA-256/384/512, SHA hashing, Diffie-Hellman KPP, CRC32, base64, scatterlists, random numbers, unaligned access, and NVMe auth UAPI definitions.

## Integration Points
`host/auth.c` uses these helpers for DH-HMAC-CHAP negotiation and secure concatenation. `common/tests/auth_kunit.c` validates generated PSK, digest, and TLS PSK derivation. Keyring code stores TLS PSKs derived here.

## Risks
This file handles sensitive key material and must zero intermediate buffers. Hash-length validation is security-critical. SHA-512 is supported for some DHCHAP steps but rejected for TLS PSK digest/derivation. The local source has duplicated harmless assignments/returns in a few places, worth confirming in build review.

## Test/Build Signals
Signals include common module build, exported-symbol resolution from host auth, KUnit vectors for TLS PSK derivation, invalid secret/CRC tests, invalid hash/DH group handling, and memory-sanitizer checks for sensitive buffer cleanup.
