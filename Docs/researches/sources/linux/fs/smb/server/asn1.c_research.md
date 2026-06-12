# Research: sources/linux/fs/smb/server/asn1.c

## Purpose
This file handles SPNEGO ASN.1/BER parsing and minimal SPNEGO response construction for ksmbd authentication. It decodes NegTokenInit/NegTokenTarg blobs, records offered mechanisms on the connection, extracts mechanism tokens, and builds NTLMSSP SPNEGO wrapper blobs.

## Important APIs/Data Structures
Public APIs are `ksmbd_decode_negTokenInit()`, `ksmbd_decode_negTokenTarg()`, `build_spnego_ntlmssp_neg_blob()`, and `build_spnego_ntlmssp_auth_blob()`. ASN.1 decoder callbacks include `ksmbd_gssapi_this_mech()`, `ksmbd_neg_token_init_mech_type()`, `ksmbd_neg_token_init_mech_token()`, and `ksmbd_neg_token_targ_resp_token()`. The connection fields `auth_mechs`, `preferred_auth_mech`, `mechToken`, and `mechTokenLen` are updated here.

## Control Flow
Decode functions call `asn1_ber_decoder()` with generated SPNEGO decoders. OID callbacks validate SPNEGO, classify offered mechanisms as NTLMSSP, MS Kerberos, Kerberos, or user-to-user Kerberos, and set the preferred mechanism to the first recognized offer. Token callbacks duplicate the ASN.1 value into the connection. Build functions compute DER/BER length encoding, allocate a buffer, encode nested tags, and copy either an NTLM challenge blob or auth result.

## Dependencies
The file depends on the kernel ASN.1 decoder, OID registry, generated SPNEGO decoder headers, `connection.h`, `auth.h`, and `glob.h` allocation/debug helpers.

## Integration Points
SMB2 session setup calls into this file when SPNEGO security blobs are negotiated. `auth.c` consumes the extracted token and mechanism choice; response construction wraps NTLMSSP output in SPNEGO for clients that negotiated extended security.

## Risks
ASN.1 length calculation is security-sensitive because malformed blobs are network input. `ksmbd_neg_token_alloc()` overwrites connection token pointers without local freeing, so callers must own lifecycle. Incorrect OID handling can reject valid clients or select a weaker/unintended mechanism.

## Test/Build Signals
Build signals include generated ASN.1 headers being available. Runtime signals include NTLMSSP and Kerberos SPNEGO session setup, invalid OID rejection with `-EBADMSG`, zero-length token rejection, and successful response blob parsing by Windows and Samba clients.
