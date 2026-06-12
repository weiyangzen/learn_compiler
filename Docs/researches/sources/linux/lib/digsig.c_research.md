# Research: sources/linux/lib/digsig.c

## Purpose
This file implements legacy RSA digital signature verification using user keys and SHA-1 hashing. It verifies data integrity against a signature header and a public key found by key ID.

## Important APIs/Data Structures
The exported API is `int digsig_verify(struct key *keyring, const char *sig, int siglen, const char *data, int datalen)`. Internal helpers are `pkcs_1_v1_5_decode_emsa()` for PKCS#1 v1.5 padding removal and `digsig_verify_rsa()` for MPI-based RSA verification. It uses `struct signature_hdr`, `struct pubkey_hdr`, user-key payloads, MPI values for modulus/exponent/signature, and a SHA-1 digest buffer.

## Control Flow
`digsig_verify()` validates the signature header, rejects non-RSA algorithms, derives the key name from the big-endian key ID, finds the key in a supplied keyring or via `request_key()`, hashes the data plus signature header with SHA-1, and calls `digsig_verify_rsa()` on the signature MPI payload. The RSA helper locks the key, validates public-key metadata, reads modulus and exponent MPIs, computes `sig^e mod n`, left-pads the result to modulus length, decodes PKCS#1 v1.5 EMSA padding, compares it with the hash, frees all temporary MPIs/buffers, and unlocks the key.

## Dependencies
The file depends on the kernel key retention service, user key type, MPI library, SHA-1 crypto implementation, slab allocation, endian helpers, and module infrastructure.

## Integration Points
Callers provide signed data and optionally a keyring. The function searches user keys by key ID string and returns 0 only when the signature matches. It exports `digsig_verify()` for GPL modules.

## Risks
Only RSA is supported and the hash is SHA-1, which is a legacy security choice. Padding validation is strict but minimal and assumes the decrypted message length matches expectations. Key payload parsing must avoid malformed MPI lengths. All failure modes collapse to `-EINVAL` after RSA verification, reducing diagnostic detail.

## Test/Build Signals
Signals include builds with key, MPI, and SHA-1 support; tests with valid RSA signatures; missing, revoked, malformed, or wrong-algorithm keys; bad padding; wrong data; and too-short signatures.
