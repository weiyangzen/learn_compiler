# Research: sources/linux/net/sunrpc/auth_gss/gss_krb5_unseal.c

## Purpose
`gss_krb5_unseal.c` verifies RFC 4121 Kerberos v2 MIC tokens received by RPCSEC_GSS.

## Important APIs and Data Structures
- `gss_krb5_verify_mic_v2()` validates token ID, direction flags, sealed flag absence, filler bytes, checksum, and context expiry.
- It selects the peer's signing transform from `krb5_ctx`: acceptor signing key for initiator-side verification, initiator signing key for acceptor-side verification.
- It uses fixed-size checksum storage sized by `GSS_KRB5_MAX_CKSUM_LEN`.

## Control Flow
Verification parses the token header, rejects wrong token IDs or invalid flag direction, rejects sealed MIC tokens, and validates required filler bytes. It recomputes the checksum over the received token header and message body using `gss_krb5_checksum()`, compares the result with the token checksum, then checks context end time. The embedded sequence number is deliberately not checked here because RPCSEC_GSS validates sequence numbers at its own layer.

## Dependencies
This file depends on Kerberos token constants, XDR buffers, time helpers, and checksum logic in `gss_krb5_crypto.c`.

## Integration Points
`gss_krb5_mech.c` installs this as `.verify_mic` for supported enctypes. `auth_gss.c` invokes it through generic `gss_verify_mic()` when validating reply verifiers and integrity service checksums.

## Risks
Direction-flag logic is easy to invert and would either reject valid peers or accept reflected tokens. The code uses `memcmp()` for checksum comparison here, unlike decrypt paths that use `crypto_memneq()`; because MIC tokens are authentication data, timing characteristics may deserve scrutiny. Skipping sequence-number verification is intentional for RPCSEC_GSS but would be wrong for a different GSS consumer.

## Test and Build Signals
No direct KUnit test validates full MIC token parsing. Indirect build/test signals come from checksum tests and RPCSEC_GSS integration with Kerberos verifiers.
