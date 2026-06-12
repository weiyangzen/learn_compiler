# Research: sources/linux/fs/smb/client/cifsencrypt.c

## Purpose

`cifsencrypt.c` implements cryptographic helpers for CIFS/SMB authentication and signing. It calculates request signatures over `smb_rqst` vectors, constructs NTLMv2 target-info and response blobs, derives NTLMv2 session keys, performs NTLMSSP ARC4 key wrapping for legacy session setup, and releases per-server SMB3 AEAD crypto transforms.

## Important APIs/Data Structures

- Public functions: `__cifs_calc_signature`, `setup_ntlmv2_rsp`, `calc_seckey`, and `cifs_crypto_secmech_release`.
- `struct cifs_calc_sig_ctx` from `cifsglob.h` selects MD5, HMAC-SHA256, or AES-CMAC update/final operations.
- NTLMv2 helpers operate on `struct cifs_ses`, `struct ntlmssp2_name`, `struct ntlmv2_resp`, session `auth_key`, domain/user names, server challenge keys, and target info AV pairs.
- `cifs_secmech` in `struct TCP_Server_Info` holds SMB3 AEAD `enc` and `dec` transforms released here.
- Uses Linux crypto library contexts for MD5, HMAC-MD5, HMAC-SHA256, AES-CMAC, AEAD, and ARC4.

## Control Flow

- Signature calculation wraps request kvecs into an iterator, validates that a header larger than four bytes exists, feeds both header vectors and data iterator into the selected crypto context, and finalizes into the caller's signature buffer.
- NTLMv2 setup either parses server-provided AV pairs from an NTLMSSP challenge or builds a default WORKGROUP AV blob. It derives a timestamp from AV pairs or current time, adds a `cifs/<hostname>` SPN AV pair, fills the NTLMv2 response structure, computes the NTLMv2 hash from password/user/domain data, computes the client response, and stores the session key at the start of `auth_key.response`.
- `calc_seckey()` generates a random secondary key, uses ARC4 keyed by the existing session key to produce NTLMSSP ciphertext, then replaces `auth_key.response` with the random session key.
- `cifs_crypto_secmech_release()` frees and nulls encryption/decryption AEAD transforms attached to a server.

## Dependencies

- Includes `cifsglob.h`, `cifs_debug.h`, `cifs_unicode.h`, `cifsproto.h`, and `ntlmssp.h`.
- Uses Unicode conversion helpers, NT time conversion, random number generation, FIPS state, iov iteration, and Linux crypto library primitives.
- Calls `E_md4hash()` for NT hash derivation and `cifs_server_lock()` while mutating session auth key state.

## Integration Points

- Transport and dialect signing code call `__cifs_calc_signature()` with an initialized signing context.
- Session setup code calls `setup_ntlmv2_rsp()` for NTLMv2 authentication and `calc_seckey()` for NTLMSSP session-key wrapping.
- Connection teardown and reconnect cleanup call `cifs_crypto_secmech_release()` to drop SMB3 encryption transforms.
- `cifsproto.h` exposes these APIs to SMB1/SMB2/SMB3 session and transport code.

## Risks

- FIPS mode disables NTLMv2 response setup and ARC4 session-key wrapping, returning `-EOPNOTSUPP` or `-ENODEV`; callers must handle this as an authentication failure path.
- `set_auth_key_response()` replaces `ses->auth_key.response`; error handling must preserve length/pointer invariants and free the old target-info blob securely.
- AV-pair parsing must reject malformed lengths and bounds; mistakes can corrupt authentication blobs or read past the challenge data.
- Credential-derived buffers must be freed with sensitive-data handling where appropriate.
- Signature calculation relies on complete iterator processing; short iteration returns traced `-EIO`.

## Test/Build Signals

- This source directly includes and calls Linux crypto interfaces for AEAD, AES-CBC-MAC helpers, ARC4, MD5, SHA2, and HMAC contexts, so missing crypto support appears as build/link failures.
- Authentication tests should cover both normal and FIPS-enabled behavior because this file explicitly gates NTLMv2/ARC4 paths on `fips_enabled`.
- Useful validation includes NTLMv2 mount/session setup tests, FIPS-mode authentication failure tests, SMB signing verification, encrypted-share connect/disconnect tests, and fault injection around allocation and malformed AV pairs.
