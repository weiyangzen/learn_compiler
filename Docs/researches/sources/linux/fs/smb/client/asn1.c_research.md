# Research: sources/linux/fs/smb/client/asn1.c

## Purpose
This file implements ASN.1 decoder callbacks for CIFS SPNEGO NegTokenInit blobs. It validates that the outer GSSAPI mechanism is SPNEGO and records which authentication mechanisms the server advertises.

## Important APIs/Data Structures
- `decode_negTokenInit` runs the generated `cifs_spnego_negtokeninit_decoder` against a security blob.
- `cifs_gssapi_this_mech` validates the header OID against `OID_spnego`.
- `cifs_neg_token_init_mech_type` maps mechanism OIDs into booleans on `struct TCP_Server_Info`.
- Server flags set here include `sec_mskerberos`, `sec_kerberosu2u`, `sec_kerberos`, `sec_ntlmssp`, and `sec_iakerb`.

## Control Flow
`decode_negTokenInit` passes the server pointer as decoder context. As the generated ASN.1 decoder walks the blob, it calls `cifs_gssapi_this_mech` for the wrapper OID and `cifs_neg_token_init_mech_type` for offered mechanism OIDs. Unexpected wrapper OIDs abort with `-EBADMSG`; unsupported mechanism OIDs are logged but do not fail decoding.

## Dependencies
The code depends on the generated ASN.1 header, the kernel ASN.1 BER decoder, OID registry lookup and formatting helpers, CIFS debug logging, and CIFS global server structures.

## Integration Points
The decoded server authentication flags feed session setup and SPNEGO key description generation in `cifs_spnego.c`. The Makefile ensures `asn1.o` depends on the generated ASN.1 header.

## Risks
Decoder correctness depends on generated ASN.1 grammar alignment with SPNEGO NegTokenInit. Unsupported OIDs are nonfatal, so callers must handle missing preferred mechanisms later. A malformed wrapper OID produces hard failure, while mechanism list anomalies only influence negotiated security flags.

## Test/Build Signals
Build signals include successful generation and inclusion of `cifs_spnego_negtokeninit.asn1.h`. Runtime signals include decoding blobs that advertise Kerberos, Microsoft Kerberos, NTLMSSP, IAKerb, unsupported OIDs, and malformed non-SPNEGO wrappers.
