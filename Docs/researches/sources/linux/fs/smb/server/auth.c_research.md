# Research: sources/linux/fs/smb/server/auth.c

## Purpose
This file implements ksmbd authentication cryptography: GSS negotiation header generation, NTLMv2 validation, NTLMSSP challenge construction, optional Kerberos IPC authentication, SMB2/SMB3 signing, SMB3 key derivation, preauth hashing, and SMB3 transform encryption/decryption.

## Important APIs/Data Structures
Major APIs include `ksmbd_copy_gss_neg_header()`, `ksmbd_auth_ntlmv2()`, `ksmbd_decode_ntlmssp_auth_blob()`, `ksmbd_decode_ntlmssp_neg_blob()`, `ksmbd_build_ntlmssp_challenge_blob()`, `ksmbd_krb5_authenticate()`, signing-key/encryption-key generation functions, `ksmbd_gen_preauth_integrity_hash()`, and `ksmbd_crypt_message()`. It manipulates `struct ntlmssp_auth`, NTLMSSP message structures, `struct ksmbd_session` keys, `struct ksmbd_conn` negotiated cipher/signing fields, and crypto scatterlists.

## Control Flow
NTLMv2 authentication computes an NTLMv2 hash from the user's stored passkey, uppercased UTF-16 username, and domain; verifies the client response against the server challenge; and derives the session key. NTLMSSP negotiation records client flags and challenge construction chooses compatible signing/sealing flags, creates a random challenge, and encodes target information. Kerberos, when enabled, delegates SPNEGO validation to userspace IPC and imports the returned user and session key. Signing streams all response/request iovecs through HMAC-SHA256 or AES-CMAC. Encryption/decryption obtains the session key, selects pooled GCM/CCM context, builds scatterlists over the transform header and payload, and calls the AEAD API.

## Dependencies
Dependencies include kernel crypto helpers for MD5 HMAC, SHA256 HMAC, SHA512, AES-CMAC, AEAD, ARC4, random bytes, scatterlists, FIPS state, Unicode conversion, session/user management, IPC transport, and crypto context pooling.

## Integration Points
SMB2 session setup, negotiate, signing verification, encrypted transform handling, and Kerberos userspace daemon IPC all integrate here. `crypto_ctx.c` provides AEAD transform reuse; `user_config.c` supplies passkeys and user identity.

## Risks
This is security-critical code. Boundary checks on NTLMSSP offsets and lengths protect against malformed blobs, but any missed validation can lead to overreads. FIPS disables NTLMv2. Key exchange still uses ARC4 for NTLMSSP compatibility. Scatterlist construction must handle vmalloc-backed buffers correctly.

## Test/Build Signals
Build signals include crypto dependency availability and Kerberos conditional compilation. Runtime signals include NTLMv2 success/failure, FIPS rejection, Kerberos success/failure via IPC, SMB 2.0/3.x signing validation, SMB 3.0/3.1.1 encryption with AES-CCM/GCM and 128/256-bit ciphers, and malformed transform/auth blob rejection.
