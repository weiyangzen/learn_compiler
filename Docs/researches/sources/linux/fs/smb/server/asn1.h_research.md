# Research: sources/linux/fs/smb/server/asn1.h

## Purpose
This header exposes ksmbd's SPNEGO ASN.1 decode and response-build entry points to authentication/session setup code.

## Important APIs/Data Structures
The declarations are `ksmbd_decode_negTokenInit()`, `ksmbd_decode_negTokenTarg()`, `build_spnego_ntlmssp_neg_blob()`, and `build_spnego_ntlmssp_auth_blob()`. The APIs pass raw security blobs, lengths, a `struct ksmbd_conn *`, and allocated output buffers plus 16-bit buffer lengths.

## Control Flow
There is no implementation flow here. Callers decode incoming SPNEGO blobs into connection state, then build outgoing NTLMSSP-negotiation or authentication-result wrappers when needed.

## Dependencies
The header forward-uses `struct ksmbd_conn` but does not declare it locally; includers must have a compatible declaration or include order. It also uses `u16` and pointer types from kernel headers.

## Integration Points
It integrates `asn1.c` with SMB2 session setup and authentication code. The caller is responsible for freeing buffers allocated by the build functions and for observing connection-owned mechanism token state.

## Risks
The output buffer APIs allocate memory but the ownership contract is implicit. Length parameters are `int` for input and `u16` for output, so oversized constructed blobs must remain within SMB session setup expectations.

## Test/Build Signals
Build signals are prototypes matching `asn1.c` definitions and callers. Runtime signals are successful SPNEGO decode/build in NTLMSSP and Kerberos session setup paths.
