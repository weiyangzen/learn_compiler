# Research: sources/linux/security/keys/trusted-keys/trusted_dcp.c

## Purpose
Implements trusted keys over NXP DCP hardware-bound AES keys. Because DCP does not directly seal arbitrary data, the file defines a custom authenticated blob format that wraps a random blob encryption key with the DCP device key.

## Important APIs and Data Structures
- `struct dcp_blob_fmt` contains version, encrypted blob key, nonce, payload length, and AES-GCM payload plus tag.
- `dcp_trusted_key_ops` exposes non-migratable seal/unseal/init/exit operations.
- Module parameters `dcp_use_otp_key` and `dcp_skip_zk_test` select OTP versus UNIQUE key and zero-key self-test behavior.
- `do_dcp_crypto()` uses `ecb-paes-dcp` to wrap or unwrap the blob key.
- `do_aead_crypto()` uses `gcm(aes)` for payload confidentiality and integrity.

## Control Flow
Sealing computes blob size, allocates a temporary AES-128 BEK, generates nonce and BEK, encrypts the payload with AES-GCM, encrypts the BEK with the DCP hardware key, stores little-endian payload length, and records blob length. Unsealing validates format version and length, decrypts the BEK, then verifies/decrypts the AES-GCM payload into `p->key`. Initialization runs a zero-key test unless skipped and registers the trusted key type.

## Dependencies
Depends on the crypto API for AEAD and skcipher operations, DCP PAES constants from `soc/fsl/dcp.h`, trusted-key core types, and kernel random bytes.

## Integration Points
Selected by `trusted_core.c` via `dcp_trusted_key_ops`. The core supplies random payload bytes; DCP supplies only sealing and unsealing, not `get_random`.

## Risks
Security depends on correct AEAD tag sizing and never reusing the BEK/nonce pair. The zero-key test is a guard against insecure device state but can be bypassed by module parameter. Plain BEK memory is explicitly zeroed; future changes must preserve that. Blob format changes require versioning.

## Test/Build Signals
Requires `CONFIG_CRYPTO_DEV_MXS_DCP`. Tests should cover seal/load round trips, bad version, bad blob length, authentication failure, OTP/UNIQUE parameter behavior, and failure when the zero-key test detects insecure mode.
