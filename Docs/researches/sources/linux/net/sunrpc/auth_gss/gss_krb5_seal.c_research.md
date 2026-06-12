# Research: sources/linux/net/sunrpc/auth_gss/gss_krb5_seal.c

## Purpose
`gss_krb5_seal.c` creates RFC 4121 Kerberos v2 MIC tokens for RPCSEC_GSS integrity verification.

## Important APIs and Data Structures
- `setup_token_v2()` writes the MIC token header, direction/subkey flags, filler bytes, and reserves checksum space.
- `gss_krb5_get_mic_v2()` fills the sequence number, computes the keyed checksum over the XDR text plus token header, and reports context expiry.
- It uses `struct krb5_ctx` for flags, initiator/acceptor signing transforms, checksum length, sequence counter, and end time.

## Control Flow
The MIC path chooses flags based on initiator/acceptor role and acceptor-subkey status, initializes a token header, atomically increments the 64-bit send sequence number, copies that sequence into the header, then calls `gss_krb5_checksum()` with the token header and message body. After checksum generation it compares the Kerberos context end time with real time and returns either complete or context-expired status.

## Dependencies
This file depends on Kerberos constants, Linux atomic/time helpers, random/crypto headers, and `gss_krb5_checksum()` from `gss_krb5_crypto.c`.

## Integration Points
`gss_krb5_mech.c` assigns `gss_krb5_get_mic_v2()` as the `.get_mic` callback for supported enctypes. `auth_gss.c` calls generic `gss_get_mic()` to produce RPC call verifiers and integrity service checksums, which dispatch here for Kerberos contexts.

## Risks
Token header layout, byte order, filler bytes, and flag direction semantics must match RFC 4121 and peer expectations. The sequence number is intentionally cleartext for v2 tokens; misuse or double-increment would break verifier matching. Context expiry is reported after producing a MIC, which callers must interpret correctly.

## Test and Build Signals
There is no direct KUnit suite for full MIC token generation in this file. Indirect signals are successful verifier generation in RPCSEC_GSS traffic and checksum vector coverage in `gss_krb5_test.c`.
