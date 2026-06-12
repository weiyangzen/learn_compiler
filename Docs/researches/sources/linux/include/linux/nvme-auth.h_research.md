# Research: sources/linux/include/linux/nvme-auth.h

## Purpose
`nvme-auth.h` declares helpers for NVMe DH-HMAC-CHAP authentication and TLS PSK derivation. It provides key representation, hash/DH group lookup, HMAC context handling, key parsing/transformation, challenge calculation, Diffie-Hellman key generation, and digest derivation.

## Important APIs/Data Structures
- `struct nvme_dhchap_key` stores key length, hash identifier, and flexible key bytes.
- `struct nvme_auth_hmac_ctx` stores a selected HMAC ID and one of SHA-256, SHA-384, or SHA-512 HMAC contexts.
- Lookup helpers map DH group and HMAC IDs to names, crypto KPP names, hash lengths, and IDs.
- Key helpers include `nvme_auth_extract_key()`, `nvme_auth_alloc_key()`, `nvme_auth_transform_key()`, `nvme_auth_parse_key()`, and `nvme_auth_free_key()`.
- Crypto helpers include augmented challenge, private/public/session key generation, PSK generation, digest generation, and TLS PSK derivation.

## Control Flow
Authentication code parses a configured secret into an `nvme_dhchap_key`, negotiates hash and DH parameters, initializes an HMAC context, derives challenge responses or session keys, then formats digests or TLS PSKs for the selected transport flow. Sequence numbers come from `nvme_auth_get_seqnum()`.

## Dependencies
The header depends on kernel crypto KPP support and SHA-2 HMAC context definitions. It also relies on NVMe authentication constants defined in `nvme.h` for hash IDs, DH group IDs, and message formats.

## Integration Points
NVMe host and target authentication paths use these helpers during NVMe-oF connect/auth-send/auth-receive flows. `nvme-keyring.h` can store or retrieve TLS PSKs derived from this authentication material.

## Risks
Secrets and derived keys require careful allocation, zeroing, and freeing in implementations. Negotiation must reject unsupported hashes and DH groups. Flexible array sizing must use `nvme_auth_key_struct_size()` to avoid under-allocation.

## Test/Build Signals
Tests should cover key parsing, invalid secrets, every supported hash length, DH group negotiation, generated challenge/digest vectors, and failure behavior when crypto transforms are unavailable. Build signals include crypto API availability for configured NVMe authentication support.
