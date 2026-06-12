# Research: sources/linux/fs/smb/client/smb1session.c

## Purpose
This file implements SMB1 `SESSION_SETUP_ANDX` authentication. It supports old-style NTLMv2 session setup, Kerberos/SPNEGO when upcall support is enabled, and two-phase raw NTLMSSP negotiate/authenticate over extended security.

## Important APIs/Data Structures
- `CIFS_SessSetup()` is the public SMB1 session setup entry point.
- `struct sess_data` tracks the session, server, NLS table, current auth step function, result, request length, buffer type, and three-part `kvec` request.
- `cifs_ssetup_hdr()` fills fields common to all session setup variants.
- `sess_auth_ntlmv2()`, `sess_auth_kerberos()`, `sess_auth_rawntlmssp_negotiate()`, and `sess_auth_rawntlmssp_authenticate()` implement authentication flows.
- String helpers encode/decode Unicode or ASCII OS, LANMAN, user, and domain strings.

## Control Flow
`CIFS_SessSetup()` allocates `sess_data`, calls `select_sec()` to choose the auth function via shared `cifs_select_sectype()`, then repeatedly invokes `sess_data->func` until the selected flow completes. NTLMv2 uses one request with the NTLMv2 response and string area. Kerberos obtains a SPNEGO key, sends the security blob, validates response word count and blob bounds, and decodes returned server strings. Raw NTLMSSP first sends a negotiate blob, accepts `NT_STATUS_MORE_PROCESSING_REQUIRED`, decodes the challenge, then sends an authenticate blob using the UID returned by the challenge response.

## Dependencies
The file depends on SMB1 command/header helpers, NTLMSSP blob builders from `sess.c`, SPNEGO upcall support, Unicode conversion, CIFS debug helpers, and SMB1 protocol structures. Kerberos support depends on `CONFIG_CIFS_UPCALL`.

## Integration Points
`smb1ops.c` wires this file through `.sess_setup = CIFS_SessSetup`. Successful setup establishes `ses->Suid`, stores server OS/NOS/domain strings, and calls `sess_establish_session()` to publish session keys and initialize signing sequence state. Signing code in `smb1encrypt.c` consumes the established session key.

## Risks
Session setup handles sensitive key material and must free or zero buffers on every exit path. Unicode string alignment, byte-count calculation, security blob length validation, and response word-count checks are all protocol-critical. Raw NTLMSSP spans two requests and must preserve the server-provided UID between phases.

## Test/Build Signals
Build signals include SMB1 legacy support with and without `CONFIG_CIFS_UPCALL`. Runtime tests should cover NTLMv2, raw NTLMSSP, Kerberos/SPNEGO, guest login reporting, signing-required sessions, malformed response word counts, overlarge security blob lengths, and cleanup after failed authentication.
