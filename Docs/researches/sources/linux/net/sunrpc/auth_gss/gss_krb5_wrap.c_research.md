# Research: sources/linux/net/sunrpc/auth_gss/gss_krb5_wrap.c

## Purpose
`gss_krb5_wrap.c` constructs and unwraps RFC 4121 Kerberos v2 WRAP tokens for RPCSEC_GSS privacy service, including token header insertion, encrypted payload handling, rotation count handling, header verification, buffer redaction, and slack reporting.

## Important APIs and Data Structures
- `rotate_buf_a_little()`, `_rotate_left()`, and `rotate_left()` rotate XDR sub-buffers to handle nonzero RRC fields.
- `gss_krb5_wrap_v2()` inserts the wrap token header, sets sealed/direction/subkey flags, writes the sequence number, and dispatches to the enctype encrypt callback.
- `gss_krb5_unwrap_v2()` validates token header fields, applies RRC rotation, dispatches to the enctype decrypt callback, validates decrypted header copy, trims token/confounder/checksum material, and reports `slack` and `align`.

## Control Flow
Wrapping extends the head iovec by the Kerberos token header length, writes token ID and flags, sets EC/RRC fields to zero, stores a 64-bit sequence number, then lets the enctype-specific encrypt path insert confounder, copy plaintext header, encrypt payload, and append checksum. Unwrapping checks the incoming header, rotates encrypted data if RRC is nonzero, decrypts the payload, verifies the decrypted copy of the header against the visible header, checks expiry, slides the plaintext into place, trims trailing EC/header/checksum bytes, and computes receive-buffer slack information for the generic GSS client.

## Dependencies
This file depends on XDR buffer read/write/subsegment/trim helpers, page APIs, Kerberos constants, `xdr_extend_head()`, and enctype-specific encrypt/decrypt callbacks from `gss_krb5_crypto.c`.

## Integration Points
`gss_krb5_mech.c` assigns these functions to the `.wrap` and `.unwrap` callbacks in each supported enctype. `auth_gss.c` invokes generic `gss_wrap()` for privacy requests and `gss_unwrap()` for privacy replies, then uses returned slack/alignment values to size future receive buffers.

## Risks
XDR buffer mutation and rotation are subtle, especially for noncontiguous head/page/tail layouts. Header comparison intentionally ignores EC/RRC differences but validates token ID, flags, filler, and sequence bytes; changing the checked ranges can affect interoperability and security. The unwrap path maps any decrypt error to failure except expiry handling by the decrypt callback, so diagnostic precision is limited. Slack calculations must match bytes removed from head and tail or later receives can be undersized.

## Test and Build Signals
No direct KUnit test covers full WRAP token mutation. Indirect tests cover the encryption/decryption primitives and checksums used by the callbacks. Runtime signals are successful `krb5p` RPC traffic and `rpcgss` wrap/unwrap tracepoints from higher layers.
