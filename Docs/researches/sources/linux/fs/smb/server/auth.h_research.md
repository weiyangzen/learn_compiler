# Research: sources/linux/fs/smb/server/auth.h

## Purpose
This header declares the authentication, signing, key-derivation, preauth, and encryption APIs used across ksmbd session setup and message processing.

## Important APIs/Data Structures
It defines authentication mechanism flags `KSMBD_AUTH_NTLMSSP`, `KSMBD_AUTH_KRB5`, `KSMBD_AUTH_MSKRB5`, and `KSMBD_AUTH_KRB5U2U`, plus constants for GSS blob length/padding, HMAC/NT hash sizes, SMB1 signature/session key sizes, and NTLM response size. Function prototypes cover GSS header copy, NTLMv2 validation, NTLMSSP blob decode/build, Kerberos authentication, SMB2/SMB3 signing, SMB3 signing/encryption key generation, preauth hash generation, and message crypt/decrypt.

## Control Flow
The header itself has no executable flow. Conditional `CONFIG_SMB_SERVER_KERBEROS5` changes the expected fixed GSS negotiate header size and padding, which affects buffers populated by `auth.c`.

## Dependencies
It includes `ntlmssp.h` and forward-declares ksmbd session, connection, work, and kvec types. Consumers must supply protocol constants and SMB2/3 structures from surrounding includes.

## Integration Points
SMB2 session setup uses the decode/authenticate/key-generation APIs. Message receive/send paths use signing, preauth hash, and transform encryption declarations. ASN.1/SPNEGO code uses the authentication mechanism flags.

## Risks
API misuse is the main risk: callers must pass correctly sized NTLMSSP structures, session buffers, and iovec arrays. The Kerberos config-dependent GSS size is part of ABI-like response layout inside ksmbd, so mismatched assumptions can break negotiation.

## Test/Build Signals
Build signals are prototype agreement with `auth.c` and successful builds with Kerberos enabled and disabled. Runtime signals include authenticated session setup, generated signing/encryption keys, and successful encrypted/signed SMB traffic.
